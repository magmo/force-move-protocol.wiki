# Solidity Best Practices

>There's an underhanded solidity coding contest running 24/7, it's called 'Ethereum'

## Overflows/Underflows
You should have come across the SafeMath library in the Cryptozombies course (Lesson 5, Chapter 9). Integer overflows [are real](https://solidity.readthedocs.io/en/v0.4.21/frequently-asked-questions.html#how-do-for-loops-work)! See:
>If you use for (var i = 0; i < a.length; i ++) { a[i] = i; }, then the type of i will be inferred only from 0, whose type is uint8. This means that if a has more than 255 elements, your loop will not terminate because i can only hold values up to 255.
>
> Better use for (uint i = 0; i < a.length...

Protect against integer overflows by always using SafeMath, and avoiding type inference with the `var` keyword.

See also:
[Overflows & Underflows](https://medium.com/loom-network/how-to-secure-your-smart-contracts-6-solidity-vulnerabilities-and-how-to-avoid-them-part-1-c33048d4d17d) and [SafeMath to protect from overflows](https://ethereumdev.io/safemath-protect-overflows/)

## External function calls
Special care must always be taken when calling functions external to a contract.
TODO: Understand what's meant by this:
> the recipient can call this function again as part of the receiving call before `send` returns

See: [simple open auction](https://solidity.readthedocs.io/en/v0.4.21/solidity-by-example.html#simple-open-auction)

## Integer division
TODO: Verify that this is true! (It's not in any recent release notes.)
>Division on integer literals used to truncate in earlier versions, but it will now convert into a rational number, i.e. 5 / 2 is not equal to 2, but to 2.5.

See [here](https://solidity.readthedocs.io/en/v0.4.21/types.html#rational-and-integer-literals).

## Gotchas
### All storage is 256-bits wide.
[TODO: What are the implications of this?] From [the docs](https://solidity.readthedocs.io/en/v0.4.21/introduction-to-smart-contracts.html#storage-memory-and-the-stack):
>Each account has a persistent memory area which is called storage. Storage is a key-value store that maps 256-bit words to 256-bit words.


### Right-bit-shifts
From [here](https://solidity.readthedocs.io/en/v0.4.21/types.html#integers):
>The results produced by shift right of negative values of signed integer types is different from those produced by other programming languages. In Solidity, shift right maps to division so the shifted negative values are going to be rounded towards zero (truncated). In other programming languages the shift right of negative values works like division with rounding down (towards negative infinity).

### Data location
Whether or not a copy of data is made or a reference is created depends on the context. See [the docs](https://solidity.readthedocs.io/en/v0.4.21/types.html#data-location)

### Multi-dimensional arrays
[link](https://solidity.readthedocs.io/en/v0.4.21/types.html#arrays)
>As an example, an array of 5 dynamic arrays of uint is uint[][5] (note that the notation is reversed when compared to some other languages).

### Transaction costs and testing

While testing the behaviour of functions that send ether between accounts, one needs to consider transaction costs. There are a couple of work-arounds for this:
1. use `web3.eth.sendTransaction({other_params, gasPrice: 0})`
2. designate `accounts[0]` to pay transaction fees, and use other accounts to test behaviour

(2) is limiting, since sometimes a function must be called by a particular user.

### The Fallback function
The fallback function of a contract, which is an unnamed function, is called in two cases:
1. when a function is called on a contract that has no function defined with the given signature
2. when the contract receives ether, unless it's as a recipient of a coinbase transaction (aka miner block reward) or as a destination of a selfdestruct.

The function can't be overloaded. Hence, it does not exist by default, and so at a minimum, the following is required to receive ether through transfers.
```
  function () public payable {}
```

Read [the docs](http://solidity.readthedocs.io/en/v0.4.23/contracts.html#fallback-function) for more details.

QUESTION: What behaviour would I want to be performed in both scenario 1 and 2?

### SHA3
Ethereum includes the keccak function for computing hashes, but uses different padding rules from the SHA3 specification. As a result, `keccak256(input)` disagrees with the output of `sha3(input)` in other contexts.

Starting in version 1.0, web3.utils includes `soliditySha3` which provides an implementation of ethereum's `keccak256` function. However, note that (at the time of this comment) truffle uses version 0.20.x, which doesn't yet include `soliditySha3`.

Question: How can I compare ethereum `keccak256` hashes and <insert context> SHA3 hashes?