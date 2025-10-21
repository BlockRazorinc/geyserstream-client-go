# GeyserStream-client-go
example for Geyser Stream in Go

# Document
see [document](https://blockrazor.gitbook.io/blockrazor/solana/geyser-stream/go)

# Quickstart

1. **Download git repository**
   
   `git clone https://github.com/BlockRazorinc/geyserstream-client-go.git`

2. **Change directory**
   
   `cd geyserstream-client-go`

3. **Download dependencies**
   
   `go mod tidy`

4. **Edit example.go**
	```
	// grpc server address
	grpcAddr = "geyserstream-tokyo.blockrazor.xyz:443"
	// auth token
	token = ""

	// Subscribe to block update
	subscriptBlocks = false

	// Subscribe to accounts
	subscriptAccounts   = false
	accountsFilter      = []string{}
	accountOwnersFilter = []string{}

	// Subscribe to transactions, required for tx_account_include/tx_account_exclude and vote/failed.
	subscriptTransactions       = false
	failedTransactions          = true
	voteTransactions            = true
	transactionsAccountsInclude = []string{}
	transactionsAccountsExclude = []string{}
	```

- To subscribe to block information, set subscriptBlocks to true.

- To subscribe to account information, set subscriptAccounts to true and also set the accountsFilter/accountOwnersFilter parameters.

- To subscribe to transaction information, set subscriptTransactions to true and also set the tx_account_include/tx_account_exclude and vote/failed parameters.

5. **Run**
   
   `go run example.go`
