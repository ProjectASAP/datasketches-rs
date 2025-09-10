# KLL Thread Safety Solutions

## Problem
The `KllDoubleSketch` contains `cxx::UniquePtr<ffi::OpaqueKllDoubleSketch>` which doesn't implement `Send` and `Sync` traits. This prevents using the sketch across multiple threads with errors like:
```
The KllDoubleSketch contains *const cxx::void which doesn't implement Send and Sync
```

## Root Cause
- `KllDoubleSketch` wraps a C++ object via CXX bridge
- CXX cannot automatically implement `Send`/`Sync` since it can't guarantee C++ thread safety
- The underlying DataSketches C++ library is actually thread-safe for individual sketch instances

## Solution Approaches

### 1. Arc + Mutex (Direct Approach)
**Most straightforward and commonly used**

```rust
use std::sync::{Arc, Mutex};

type ThreadSafeKllDoubleSketch = Arc<Mutex<KllDoubleSketch>>;

// Usage example:
fn example_arc_mutex() {
    let sketch = Arc::new(Mutex::new(KllDoubleSketch::new()));
    let sketch_clone = Arc::clone(&sketch);

    // In main thread
    sketch.lock().unwrap().update(1.0);
    sketch.lock().unwrap().update(2.0);

    // In another thread
    std::thread::spawn(move || {
        let mut sketch = sketch_clone.lock().unwrap();
        sketch.update(42.0);
        sketch.update(100.0);
        let quantile = sketch.get_quantile(0.5);
        println!("Median from thread: {}", quantile);
    });

    // Back in main thread
    let final_quantile = sketch.lock().unwrap().get_quantile(0.5);
    println!("Final median: {}", final_quantile);
}
```

**Pros:**
- Simple and direct
- No additional code needed
- Access to all sketch methods immediately
- Well-understood pattern

**Cons:**
- Requires explicit locking at every call site
- Lock poisoning errors exposed everywhere
- More verbose syntax

### 2. Arc + RwLock (Better for Read-Heavy Workloads)
**Use when you have many reads, fewer writes**

```rust
use std::sync::{Arc, RwLock};

type ReadHeavyKllDoubleSketch = Arc<RwLock<KllDoubleSketch>>;

fn example_rwlock() {
    let sketch = Arc::new(RwLock::new(KllDoubleSketch::new()));
    
    // Add some initial data
    {
        let mut writer = sketch.write().unwrap();
        for i in 1..=1000 {
            writer.update(i as f64);
        }
    }

    let sketch_clone = Arc::clone(&sketch);
    
    // Multiple concurrent readers
    let handles: Vec<_> = (0..4).map(|thread_id| {
        let sketch = Arc::clone(&sketch);
        std::thread::spawn(move || {
            // Multiple threads can read simultaneously
            let reader = sketch.read().unwrap();
            let median = reader.get_quantile(0.5);
            let p99 = reader.get_quantile(0.99);
            println!("Thread {}: median={}, p99={}", thread_id, median, p99);
        })
    }).collect();

    // Wait for all readers
    for handle in handles {
        handle.join().unwrap();
    }

    // Occasional writers (exclusive access)
    sketch_clone.write().unwrap().update(2000.0);
}
```

**Pros:**
- Multiple concurrent readers
- Better performance for read-heavy workloads
- Still simple to understand

**Cons:**
- Writers block all readers
- More complex than Mutex for write-heavy workloads
- Still requires explicit locking

### 3. Custom Thread-Safe Wrapper
**Best API ergonomics and encapsulation**

```rust
use std::sync::{Arc, Mutex};

pub struct ThreadSafeKllDoubleSketch {
    inner: Arc<Mutex<KllDoubleSketch>>,
}

impl ThreadSafeKllDoubleSketch {
    pub fn new() -> Self {
        Self {
            inner: Arc::new(Mutex::new(KllDoubleSketch::new())),
        }
    }

    pub fn with_k(k: u16) -> Self {
        Self {
            inner: Arc::new(Mutex::new(KllDoubleSketch::with_k(k))),
        }
    }

    pub fn update(&self, value: f64) {
        self.inner.lock().unwrap().update(value);
    }

    pub fn merge(&self, other: &ThreadSafeKllDoubleSketch) {
        let mut this = self.inner.lock().unwrap();
        let other_guard = other.inner.lock().unwrap();
        // Note: This would require a way to access the inner sketch for merging
        // The actual implementation depends on how merge is exposed
    }

    pub fn is_empty(&self) -> bool {
        self.inner.lock().unwrap().is_empty()
    }

    pub fn get_k(&self) -> u16 {
        self.inner.lock().unwrap().get_k()
    }

    pub fn get_n(&self) -> u64 {
        self.inner.lock().unwrap().get_n()
    }

    pub fn get_num_retained(&self) -> u32 {
        self.inner.lock().unwrap().get_num_retained()
    }

    pub fn is_estimation_mode(&self) -> bool {
        self.inner.lock().unwrap().is_estimation_mode()
    }

    pub fn get_min_value(&self) -> f64 {
        self.inner.lock().unwrap().get_min_value()
    }

    pub fn get_max_value(&self) -> f64 {
        self.inner.lock().unwrap().get_max_value()
    }

    pub fn get_quantile(&self, fraction: f64) -> f64 {
        self.inner.lock().unwrap().get_quantile(fraction)
    }

    pub fn get_quantiles(&self, fractions: &[f64]) -> Vec<f64> {
        self.inner.lock().unwrap().get_quantiles(fractions)
    }

    pub fn get_quantiles_evenly_spaced(&self, num: u32) -> Vec<f64> {
        self.inner.lock().unwrap().get_quantiles_evenly_spaced(num)
    }

    pub fn get_rank(&self, value: f64) -> f64 {
        self.inner.lock().unwrap().get_rank(value)
    }

    pub fn serialize(&self) -> Vec<u8> {
        let serialized = self.inner.lock().unwrap().serialize();
        serialized.as_ref().to_vec()
    }

    // Atomic operations that require multiple calls
    pub fn update_batch(&self, values: &[f64]) {
        let mut sketch = self.inner.lock().unwrap();
        for &value in values {
            sketch.update(value);
        }
    }

    pub fn get_percentiles(&self, percentiles: &[f64]) -> Vec<f64> {
        let fractions: Vec<f64> = percentiles.iter().map(|p| p / 100.0).collect();
        self.inner.lock().unwrap().get_quantiles(&fractions)
    }
}

impl Clone for ThreadSafeKllDoubleSketch {
    fn clone(&self) -> Self {
        Self {
            inner: Arc::clone(&self.inner),
        }
    }
}

impl Default for ThreadSafeKllDoubleSketch {
    fn default() -> Self {
        Self::new()
    }
}

// Usage example:
fn example_custom_wrapper() {
    let sketch = ThreadSafeKllDoubleSketch::new();
    let sketch_clone = sketch.clone();

    // Clean API - no explicit locking
    sketch.update(1.0);
    sketch.update(2.0);

    std::thread::spawn(move || {
        sketch_clone.update(42.0);
        sketch_clone.update(100.0);
        let quantile = sketch_clone.get_quantile(0.5);
        println!("Median from thread: {}", quantile);
        
        // Batch operations are atomic
        sketch_clone.update_batch(&[200.0, 300.0, 400.0]);
    });

    let final_quantile = sketch.get_quantile(0.5);
    println!("Final median: {}", final_quantile);
}
```

**Pros:**
- Clean, ergonomic API
- Hides locking complexity
- Can add convenience methods (like `update_batch`)
- Type safety - always thread-safe
- Centralized error handling

**Cons:**
- More code to maintain
- Need to implement wrapper for each method you want
- Less flexible than direct access

### 4. Channel-Based Approach (Actor Pattern)
**Best for complex coordination or when you want message passing**

```rust
use std::sync::mpsc;
use std::thread;

#[derive(Debug)]
pub enum SketchMessage {
    Update(f64),
    UpdateBatch(Vec<f64>),
    GetQuantile(f64, mpsc::Sender<f64>),
    GetQuantiles(Vec<f64>, mpsc::Sender<Vec<f64>>),
    GetStats(mpsc::Sender<SketchStats>),
    Serialize(mpsc::Sender<Vec<u8>>),
    Shutdown,
}

#[derive(Debug, Clone)]
pub struct SketchStats {
    pub n: u64,
    pub min: f64,
    pub max: f64,
    pub k: u16,
    pub num_retained: u32,
    pub is_estimation_mode: bool,
}

pub struct ChannelBasedKllDoubleSketch {
    sender: mpsc::Sender<SketchMessage>,
    handle: Option<thread::JoinHandle<()>>,
}

impl ChannelBasedKllDoubleSketch {
    pub fn new() -> Self {
        let (tx, rx) = mpsc::channel();
        
        let handle = thread::spawn(move || {
            let mut sketch = KllDoubleSketch::new();
            
            for message in rx {
                match message {
                    SketchMessage::Update(value) => {
                        sketch.update(value);
                    }
                    SketchMessage::UpdateBatch(values) => {
                        for value in values {
                            sketch.update(value);
                        }
                    }
                    SketchMessage::GetQuantile(fraction, response_tx) => {
                        let result = sketch.get_quantile(fraction);
                        let _ = response_tx.send(result);
                    }
                    SketchMessage::GetQuantiles(fractions, response_tx) => {
                        let result = sketch.get_quantiles(&fractions);
                        let _ = response_tx.send(result);
                    }
                    SketchMessage::GetStats(response_tx) => {
                        let stats = SketchStats {
                            n: sketch.get_n(),
                            min: sketch.get_min_value(),
                            max: sketch.get_max_value(),
                            k: sketch.get_k(),
                            num_retained: sketch.get_num_retained(),
                            is_estimation_mode: sketch.is_estimation_mode(),
                        };
                        let _ = response_tx.send(stats);
                    }
                    SketchMessage::Serialize(response_tx) => {
                        let serialized = sketch.serialize();
                        let _ = response_tx.send(serialized.as_ref().to_vec());
                    }
                    SketchMessage::Shutdown => {
                        break;
                    }
                }
            }
        });

        Self {
            sender: tx,
            handle: Some(handle),
        }
    }

    pub fn update(&self, value: f64) -> Result<(), mpsc::SendError<SketchMessage>> {
        self.sender.send(SketchMessage::Update(value))
    }

    pub fn update_batch(&self, values: Vec<f64>) -> Result<(), mpsc::SendError<SketchMessage>> {
        self.sender.send(SketchMessage::UpdateBatch(values))
    }

    pub fn get_quantile(&self, fraction: f64) -> Result<f64, Box<dyn std::error::Error>> {
        let (response_tx, response_rx) = mpsc::channel();
        self.sender.send(SketchMessage::GetQuantile(fraction, response_tx))?;
        Ok(response_rx.recv()?)
    }

    pub fn get_stats(&self) -> Result<SketchStats, Box<dyn std::error::Error>> {
        let (response_tx, response_rx) = mpsc::channel();
        self.sender.send(SketchMessage::GetStats(response_tx))?;
        Ok(response_rx.recv()?)
    }

    pub fn shutdown(mut self) -> Result<(), Box<dyn std::error::Error>> {
        self.sender.send(SketchMessage::Shutdown)?;
        if let Some(handle) = self.handle.take() {
            handle.join().map_err(|_| "Thread join error")?;
        }
        Ok(())
    }
}

// Usage example:
fn example_channel_based() -> Result<(), Box<dyn std::error::Error>> {
    let sketch = ChannelBasedKllDoubleSketch::new();

    // Multiple threads can send updates
    let sketch_clone = sketch.sender.clone();
    let handle = thread::spawn(move || {
        for i in 1..=1000 {
            let _ = sketch_clone.send(SketchMessage::Update(i as f64));
        }
    });

    // Main thread operations
    sketch.update(42.0)?;
    sketch.update_batch(vec![100.0, 200.0, 300.0])?;

    handle.join().unwrap();

    // Query results
    let median = sketch.get_quantile(0.5)?;
    let stats = sketch.get_stats()?;
    
    println!("Median: {}", median);
    println!("Stats: {:?}", stats);

    sketch.shutdown()?;
    Ok(())
}
```

**Pros:**
- True message passing (no shared state)
- Can handle complex coordination
- Natural backpressure
- Easy to add new operations
- Thread isolation

**Cons:**
- More complex setup
- Async-like programming model
- Communication overhead
- Query latency due to message passing

### 5. Unsafe Implementation (NOT RECOMMENDED)
**Only mentioned for completeness - avoid unless you're 100% certain**

```rust
// DO NOT USE - shown only for educational purposes
unsafe impl Send for KllDoubleSketch {}
unsafe impl Sync for KllDoubleSketch {}
```

**Why to avoid:**
- Requires deep knowledge of C++ implementation details
- C++ library could change thread safety guarantees
- Undefined behavior if assumptions are wrong
- Hard to verify correctness

## Comparison Summary

| Approach | Complexity | Performance | API Ergonomics | Maintenance |
|----------|------------|-------------|----------------|-------------|
| Arc<Mutex<T>> | Low | Good | Fair | Low |
| Arc<RwLock<T>> | Low | Better for reads | Fair | Low |
| Custom Wrapper | Medium | Good | Excellent | Medium |
| Channel-Based | High | Lower (messaging overhead) | Good | High |
| Unsafe | Low | Best | Excellent | Very High Risk |

## Recommendations

### For Quick Solutions
Use **Arc<Mutex<KllDoubleSketch>>** - it's simple, well-understood, and gets you running immediately.

### For Production Code
Use the **Custom Wrapper** approach - it provides the best user experience and encapsulates the complexity.

### For Read-Heavy Workloads
Use **Arc<RwLock<KllDoubleSketch>>** to allow concurrent reads.

### For Complex Coordination
Consider the **Channel-Based** approach if you need sophisticated message passing or coordination between threads.

### Never Use
The **unsafe implementation** unless you're a Rust expert and have thoroughly analyzed the C++ library's thread safety guarantees.

## Example Integration

Here's how you might integrate the custom wrapper into your existing code:

```rust
// In your main application
use std::thread;

fn main() {
    let sketch = ThreadSafeKllDoubleSketch::new();
    
    // Spawn multiple data producer threads
    let handles: Vec<_> = (0..4).map(|thread_id| {
        let sketch = sketch.clone();
        thread::spawn(move || {
            for i in 0..1000 {
                let value = thread_id as f64 * 1000.0 + i as f64;
                sketch.update(value);
            }
        })
    }).collect();

    // Wait for all producers
    for handle in handles {
        handle.join().unwrap();
    }

    // Analyze results
    println!("Total samples: {}", sketch.get_n());
    println!("Median: {}", sketch.get_quantile(0.5));
    println!("95th percentile: {}", sketch.get_quantile(0.95));
    println!("99th percentile: {}", sketch.get_quantile(0.99));
}
```

This solution gives you thread safety without unsafe code and maintains a clean, ergonomic API.