# P03 · Branching and overlap bounds for carry arrays of two Collatz blocks

**两种 Collatz 块的进位数组分叉与重叠界**

Consolidated draft · 合并草稿

[PDF](P03.pdf)　[TeX](main.tex)　[Code · 复算程序](checks/)　[Collection · 九篇合稿](https://github.com/zhouzhenxie/collatz-ab/blob/main/PAPERS.md)

The shortcut Collatz map records O for an odd input and E for an even input. Here A = OOOOEE and B = OOOOOEE. 以 O、E 标记简化 Collatz 映射每步输入的奇偶性。

Assume a fixed infinite positive A/B path exists. Fix $\delta>0$. Marked intervals starting before $T$ with length at least $\delta T$ have total length at most $(0.1322+o(1))T$, counting multiplicity over all eligible roots. The argument tracks overlaps through binary valuations.

假设有一条固定的无限正整数 A/B 路径。对每个固定的 $\delta>0$，把在 $T$ 之前开始且长度至少为 $\delta T$ 的标记区间按所有合格根计重，总长度至多为 $(0.1322+o(1))T$。证明用二进赋值描述区间的重叠。

## Reproduction · 复算

The [normality corollary](normalguard.tex) uses [Corollary 7.3 on progressions](https://github.com/zhouzhenxie/collatz-ab/blob/main/history/collatz-switching-bandsteps.pdf). The main overlap bound does not require that input. The 15 finite checks include [branching](checks/check_forks.py) and [periodic intervals](checks/check_periodmass.py).

正规词的平均值推论另用上面的等差数列估计。早期相关论证见 [divisors](https://github.com/zhouzhenxie/collatz-ab/blob/main/history/collatz-switching-divisors.pdf)、[relations](https://github.com/zhouzhenxie/collatz-ab/blob/main/history/collatz-switching-relations.pdf) 和 [spines](https://github.com/zhouzhenxie/collatz-ab/blob/main/history/collatz-switching-spines.pdf)。15 个脚本检验有限实例与估计中的常数。

Run from the repository root with Python 3.12 and assertions enabled. 在仓库根目录执行以下命令，保留 Python 断言。

```sh
sha256sum -c SHA256SUMS --quiet
python3 -B verify_paper.py
```

Use `python3 -B verify_paper.py --build` to check the PDF against the TeX sources with Tectonic and Poppler. 已缓存 TeX 依赖时可加 `--offline` 离线重编。

## Research status · 研究状态

The manuscript discloses generative AI assistance and awaits independent human peer review. Whether one positive integer can generate infinitely many consecutive A/B blocks remains open.

文稿已披露生成式 AI 的使用，尚未经独立人工同行评议。单个正整数能否连续走完无穷多个 A/B 块仍未解决。

[Project · 总仓库](https://github.com/zhouzhenxie/collatz-ab)　[Combined PDF · 合订本](https://github.com/zhouzhenxie/collatz-ab/blob/main/Collatz-AB-nine-papers.pdf)　[Versions · 版本与勘误](https://github.com/zhouzhenxie/collatz-ab/blob/main/docs/VERSIONS.md)
