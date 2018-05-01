A place to jot notes about truffle, and fill in gaps in the truffle documentation.

## Develop
`truffle develop` gets you a generic node (I think?) REPL which comes configured with:
1. a bunch of modules (eg. `web3`) pre-loaded
2. a connection to a local testRPC network (now synonymous with truffle ganache?)
3. a few commands defined by the truffle framework

If you write some migrations and run `truffle migrate`, the smart contracts will be deployed to the testRPC network of (2.). You can use the repl to interact with these contracts.

The available commands are defined [here](https://github.com/trufflesuite/truffle-core/blob/b3ad375993ec42bc622c7674258edc7614944482/lib/commands/index.js), though some are [excluded](https://github.com/trufflesuite/truffle-core/blob/b3ad375993ec42bc622c7674258edc7614944482/lib/commands/console.js#L24-L28).

## Testing

`truffle test` runs test files in the `./tests` directory. You test cases are automatically attached to a testRPC (ganache?) network created specifically* for the test run.
* needs confirming? What if I've specified a network in `truffle.js`?

QUESTION: I want to explore a test case. Can I include a debugger in the testing framework so that the `debugger;` keyword will take effect?

### Dynamically created contracts
Truffle dynamically creates some contracts at test time based on your local environment. For instance, the `DeployedAddresses` contract, found in the meta-file `truffle/DeployedAddresses.sol`, gives you access to the address of contracts deployed locally via `truffle migrate`.

## The test network

The test network connected to both `truffle test` and `truffle develop` comes with [10 (hard-coded) accounts](https://github.com/trufflesuite/truffle-core/blob/d99ebcbb869de9326076183bfa90ee9f460fa89c/lib/commands/develop.js#L58-L67)

QUESTION: who pays the gas fees in a transaction? It seems like it's the first address in the (hard-coded) `accounts` list.
