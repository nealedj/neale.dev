{
    "title":"Loan Amortisation Calculator",
    "app":"https://nealedj.github.io/loan-amortisation-rust/",
    "link":"https://github.com/nealedj/loan-amortisation-rust",
    "image":"/img/loan-amortisation-snip.png",
    "description":"I used a loan repayment calculator to learn how to compile Rust to WebAssembly.",
    "tags":["Rust", "WASM"],
    "featured":true
}

I wanted to try Rust and WebAssembly, so I wrote a [loan repayment calculator](https://nealedj.github.io/loan-amortisation-rust/). The maths was familiar. Getting the Rust code to run in a browser was the bit I wanted to learn.

The calculator uses a root-finding algorithm to work out the monthly payment and shows how much goes towards interest and how much pays off the loan.

{{< iframe src="https://nealedj.github.io/loan-amortisation-rust/" height="1000" >}}
