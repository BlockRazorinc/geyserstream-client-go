# BlockRazor Solana Geyser Stream Go Client

`geyserstream-client-go` is a Go example for connecting to the BlockRazor Solana Geyser Stream over gRPC. It demonstrates how to authenticate with an `x-token`, configure subscription filters, and receive block, account, and transaction updates.

The repository includes the example client, Geyser Protocol Buffers definitions, Solana storage message definitions, and generated Go protobuf/gRPC code.

## Supported subscriptions

The example in `example.go` supports the following Geyser Stream subscriptions:

| Subscription | Configuration |
|---|---|
| Blocks | `subscriptBlocks` |
| Accounts | `subscriptAccounts`, `accountsFilter`, `accountOwnersFilter` |
| Transactions | `subscriptTransactions`, `failedTransactions`, `voteTransactions`, `transactionsAccountsInclude`, `transactionsAccountsExclude` |

## Requirements

- Go 1.24.0 or later in the Go 1.24 release line
- A BlockRazor authentication token
- Access to the BlockRazor Geyser Stream service

The repository declares the Go 1.24.9 toolchain in `go.mod`.

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/BlockRazorinc/geyserstream-client-go.git
cd geyserstream-client-go
```

### 2. Download dependencies

```bash
go mod tidy
```

### 3. Configure the Geyser Stream client

Open `example.go` and set the gRPC server address and authentication token:

```go
// gRPC server address
grpcAddr = "geyserstream-tokyo.blockrazor.xyz:443"

// BlockRazor authentication token
token = ""
```

Then enable and configure the subscription you want to receive:

```go
// Subscribe to block updates
subscriptBlocks = false

// Subscribe to account updates
subscriptAccounts   = false
accountsFilter      = []string{}
accountOwnersFilter = []string{}

// Subscribe to transaction updates
subscriptTransactions       = false
failedTransactions          = true
voteTransactions            = true
transactionsAccountsInclude = []string{}
transactionsAccountsExclude = []string{}
```

### 4. Run the client

```bash
go run example.go
```

The program prints the subscription request and logs every update received from the stream with a Unix nanosecond timestamp.

## Subscribe to Solana blocks

Set `subscriptBlocks` to `true`:

```go
subscriptBlocks = true
```

The example adds a block filter named `blocks` to the Geyser `SubscribeRequest`:

```go
subscription.Blocks["blocks"] = &pb.SubscribeRequestFilterBlocks{}
```

Block updates use the `SubscribeUpdateBlock` message defined in `proto/geyser.proto`. The message can contain the slot, blockhash, rewards, block time, block height, parent slot, parent blockhash, executed transaction count, transactions, accounts, and entries.

## Subscribe to Solana accounts

Enable account subscriptions and configure the account or owner filters:

```go
subscriptAccounts = true

accountsFilter = []string{
	// Add account addresses here
}

accountOwnersFilter = []string{
	// Add owner addresses here
}
```

The example maps these values to `SubscribeRequestFilterAccounts.Account` and `SubscribeRequestFilterAccounts.Owner`.

An account subscription is also created when either `accountsFilter` or `accountOwnersFilter` contains at least one value.

Account updates use `SubscribeUpdateAccount`, which contains the account information, slot, and startup state.

## Subscribe to Solana transactions

Enable transaction subscriptions and configure the transaction filters:

```go
subscriptTransactions = true

failedTransactions = true
voteTransactions   = true

transactionsAccountsInclude = []string{
	// Add included account addresses here
}

transactionsAccountsExclude = []string{
	// Add excluded account addresses here
}
```

The example sends these values through `SubscribeRequestFilterTransactions`:

```go
subscription.Transactions["transactions_sub"] =
	&pb.SubscribeRequestFilterTransactions{
		Failed: &failedTransactions,
		Vote:   &voteTransactions,
	}

subscription.Transactions["transactions_sub"].AccountInclude =
	transactionsAccountsInclude

subscription.Transactions["transactions_sub"].AccountExclude =
	transactionsAccountsExclude
```

Transaction updates use `SubscribeUpdateTransaction`, which contains the transaction information and its slot.

## Authentication

When `token` is not empty, the client adds it to the outgoing gRPC metadata as `x-token`:

```go
if token != "" {
	md := metadata.New(map[string]string{"x-token": token})
	ctx = metadata.NewOutgoingContext(ctx, md)
}
```

## TLS and connection settings

The example calls:

```go
conn := grpc_connect(grpcAddr, false)
```

With `plaintext` set to `false`, `grpc_connect` uses the system certificate pool and TLS credentials:

```go
pool, _ := x509.SystemCertPool()
creds := credentials.NewClientTLSFromCert(pool, "")
```

The client also configures gRPC keepalive parameters:

```go
var kacp = keepalive.ClientParameters{
	Time:                10 * time.Second,
	Timeout:             time.Second,
	PermitWithoutStream: true,
}
```

These settings send a keepalive ping after 10 seconds without activity and wait 1 second for an acknowledgement.

## How the example works

The main flow in `example.go` is:

1. Connect to the configured gRPC server.
2. Create a `Geyser` client from the generated protobuf code.
3. Build a `SubscribeRequest` from the block, account, and transaction settings.
4. Add the `x-token` metadata when a token is configured.
5. Open the bidirectional `Subscribe` stream.
6. Send the subscription request.
7. Receive and log updates until the stream closes or returns an error.

The subscription request is logged as JSON before it is sent:

```text
Subscription request: {...}
```

Each received update is logged with the timestamp returned by `time.Now().UnixNano()`.

## Geyser API definitions

The `Geyser` service in `proto/geyser.proto` defines these RPC methods:

```protobuf
service Geyser {
  rpc Subscribe(stream SubscribeRequest)
      returns (stream SubscribeUpdate) {}
  rpc SubscribeReplayInfo(SubscribeReplayInfoRequest)
      returns (SubscribeReplayInfoResponse) {}
  rpc Ping(PingRequest)
      returns (PongResponse) {}
  rpc GetLatestBlockhash(GetLatestBlockhashRequest)
      returns (GetLatestBlockhashResponse) {}
  rpc GetBlockHeight(GetBlockHeightRequest)
      returns (GetBlockHeightResponse) {}
  rpc GetSlot(GetSlotRequest)
      returns (GetSlotResponse) {}
  rpc IsBlockhashValid(IsBlockhashValidRequest)
      returns (IsBlockhashValidResponse) {}
  rpc GetVersion(GetVersionRequest)
      returns (GetVersionResponse) {}
}
```

The included example calls `Subscribe`. The remaining methods are present in the Proto definition and generated client code but are not called by `example.go`.

## Repository structure

```text
.
├── README.md
├── example.go                 # Geyser Stream subscription example
├── go.mod
├── go.sum
├── pb/
│   ├── geyser.pb.go           # Generated Geyser protobuf messages
│   ├── geyser_grpc.pb.go      # Generated Geyser gRPC client
│   └── solana-storage.pb.go   # Generated Solana storage messages
└── proto/
    ├── geyser.proto           # Geyser service and subscription definitions
    └── solana-storage.proto   # Solana block and transaction definitions
```

## Documentation

See the [BlockRazor Geyser Stream Go documentation](https://docs.blockrazor.io/streams/block-stream/solana/geyser-stream/go) for additional service information.

## Frequently asked questions

### What is `geyserstream-client-go`?

`geyserstream-client-go` is a Go example for connecting to the BlockRazor Solana Geyser Stream over gRPC and receiving filtered subscription updates.

### Which Solana updates can the example subscribe to?

The example configures subscriptions for blocks, accounts, and transactions. Account subscriptions support account and owner lists, while transaction subscriptions support included and excluded account lists together with the `failed` and `vote` settings.

### How does the client authenticate?

When a token is configured, the client sends it in the `x-token` gRPC metadata field.

### Does the example use TLS?

Yes. The default call passes `false` as the `plaintext` argument, causing `grpc_connect` to create TLS credentials from the system certificate pool.

### What happens when the stream closes?

The receive loop returns when it receives `io.EOF`. Other receive errors are passed to `log.Fatalf`, which terminates the program.
