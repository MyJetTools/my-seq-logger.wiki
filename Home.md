# Welcome to the my-seq-logger wiki!

To start using SeqLogger - dependencies have to be added:

```toml
[dependencies]
my-logger = { tag = "0.2.0", git = "https://github.com/MyJetTools/my-logger.git" }
my-seq-logger = { tag = "0.2.0", git = "https://github.com/MyJetTools/my-seq-logger.git" }

rust-extensions = { tag = "last", git = "https://github.com/MyJetTools/rust-extensions.git" }
```

## Connection string format

To Setup Seq writer connection string must be specified like

```
Url=http://127.0.0.1:5678;ApiKey=123123;FlushLogsChunk=50;FlushDelay=1
```

## How to plug it

To Plug the Seq and start using it:

```rust
    SeqLogger::enable_from_connection_string(
        "SeqConnString",
        "APP_NAME",
        "APP_VERSION",
    );
```

## It's ready
Now MyLogger construction can be used anywhere from the code which will lead to flushing all the log data into the seq server
```rust
my_logger::LOGGER.write(...);
```
