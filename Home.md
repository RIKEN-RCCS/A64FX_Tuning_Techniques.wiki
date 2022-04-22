Tuning tips for A64FX:

* Fujitsu compilers vectorizes only the innermost loop. The `fullunroll_pre_simd` pragma might be useful to vectorize outer loops.

```
for (i = 0; i < n; i++) {
 #pragma loop fullunroll_pre_simd
 for (j = 0; j < 16; j++) {
  a[i][j] = b[j][i] + c[j][i];
 }
}
```