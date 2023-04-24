In v0.9 of _sockpp_, the library started moving toward more portable, thread-safe, error handling. The generic `result<T>` template introduced a function return type that can definitively be a successful return value of type `T`, or an error of type `std::error_code`.

The `result<T>` type is loosely inspired by Rust's `Result`, and is similar to the standard C++17 `variant` or `option`. The result can _either_ be a success or an error, and once determined, the success result or error value can be extracted.

At a minimum, the value resolves to a bool, so can be used to determine the failure of an operation:

```
if (!sock.read_r(buf, BUF_SZ)) {
  cerr << "Read failed" << endl;
}
```

But more likely, the success or error value would be wanted for subsequent operations or for reporting to the user:

```
auto res = sock.read_r(buf, BUF_SZ);
if (res) {
    cout << "Read " << res << " bytes" << endl;
}
else {
    cerr << "Error: " << res << endl;
}
```
The _ostream_ inserter for `result