## 🕸️ Concurrent Web Crawler with Rate Limiting

### 📌 Problem Statement

আমাদের একটা concurrent crawler লিখতে হবে যেটা goroutines ব্যবহার করে একসাথে অনেকগুলো URL crawl করতে পারবে। কিন্তু শর্ত হলো:

* প্রতি সেকেন্ডে **সর্বোচ্চ ১টা request** যাবে।
* Concurrency বজায় রাখতে হবে (অর্থাৎ Crawl() অবশ্যই goroutine হিসেবে চলবে)।

---

### ⚡ First Attempt: Using Mutex + Sleep

প্রথমে আমরা সহজভাবে একটা **mutex** ব্যবহার করে fetch function কে lock করেছিলাম:

```go
mu.Lock()
body, urls, err := fetcher.Fetch(url)
time.Sleep(1 * time.Second)
mu.Unlock()
```

✅ সুবিধা:

* প্রতিবার ১ সেকেন্ড delay হচ্ছে → effectively প্রতি সেকেন্ডে ১টা request।

❌ সমস্যা:

* সব goroutine একই lock এর জন্য wait করছে।
* মানে concurrency practically sequential হয়ে গেছে।

---

### 🚀 Final Solution: Using a Rate Limiter

Go তে idiomatic solution হলো **time.Tick** ব্যবহার করা।

```go
var limiter = time.Tick(1 * time.Second)

func Crawl(url string, depth int, wg *sync.WaitGroup) {
    defer wg.Done()
    if depth <= 0 {
        return
    }

    <-limiter // wait for token (1 per second)
    body, urls, err := fetcher.Fetch(url)
    if err != nil {
        fmt.Println(err)
        return
    }
    fmt.Printf("found: %s %q\n", url, body)

    wg.Add(len(urls))
    for _, u := range urls {
        go Crawl(u, depth-1, wg)
    }
}
```

### 🛠️ কিভাবে কাজ করে

* `time.Tick(1 * time.Second)` → প্রতি সেকেন্ডে channel এ একটা token পাঠায়।
* `<-limiter` → goroutine token না পাওয়া পর্যন্ত wait করে।
* যখন token আসে, তখনই শুধু fetch request হয়।
* ফলে concurrency বজায় থাকে (সব goroutine alive থাকে), কিন্তু request rate control হয়।

---

### ✅ Output Example

```
found: http://golang.org/ "The Go Programming Language"
found: http://golang.org/pkg/ "Packages"
found: http://golang.org/cmd/ "Commands"
...
```

Requests প্রতি সেকেন্ডে একবার করে যাচ্ছে।

---

### 📖 Lessons Learned

* **Mutex**: data corruption এড়াতে ব্যবহার করা হয়, কিন্তু এখানে সেটা sequential crawler বানিয়ে ফেলেছিল।
* **Limiter**: concurrency বজায় রেখে rate limit enforce করার জন্য perfect।

---

