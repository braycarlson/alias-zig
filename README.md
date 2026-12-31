# alias-zig

<p align="center">
    <em>A weighted sampler for Zig.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<p align="center">
    <a href="examples"><strong>Examples</strong></a>
</p>

<br>

alias-zig draws random samples from a discrete distribution with the alias method of [Vose (1991)](https://doi.org/10.1109/32.92917). The table is built once from a list of weights. Each sample is then drawn in constant time, regardless of the number of outcomes. The capacity is set at compile time, and the table does not require an allocator.
