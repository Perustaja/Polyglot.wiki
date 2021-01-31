# Perustaja.Polyglot
Classes and Types that extend C#, designed to work similarly to constructs in other languages. The goal of all code within this repository is to stay in line with how the original implementation is. That is, if some construct is from Rust, it should act and behave as close to it does in Rust. This means less reading of documentation and more immediate familiarity.

Current implementations:<br />
```Option<T>``` - Based upon Rust.<br />
```Result<T, E>``` - based upon Rust.

References:<br />
```Option<T>``` Is heavily influenced by JohnAzariah's Maybe monad [here](https://gist.github.com/johnazariah/d95c03e2c56579c11272a647bab4bc38).
