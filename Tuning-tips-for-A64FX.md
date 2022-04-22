* Fujitsu compilers vectorize only the innermost loop. The `fullunroll_pre_simd` pragma might be useful to vectorize the outer loops.

```C
for (i = 0; i < n; i++) {
 #pragma loop fullunroll_pre_simd
 for (j = 0; j < 16; j++) {
  a[i][j] = b[j][i] + c[j][i];
 }
}
```