# Good hashes using QOA

This just records results from hash-prospector that seem notable.
It isn't directly related to SMHasher, but could be useful for finalizers.

Timing information is not 100% accurate. Most of these run at between 0.117 ns/hash and 0.120 ns/hash when the
machine isn't under load. Several of these tests have slower times because the machine was under heavy load.
Compare with the best-known "xorr,mul,xorr,mul,xorr" hash, which runs at 0.115 ns/hash and has over triple the bias.

```
./prospector -q 28 -s -p xorr:16,qoa,xorr:15,qoa,xorr:15
// OR
./prospector -q 25 -s -p xorr:16,qoa,xorr:17,qoa,xorr:13

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:1a1,xorr:13
bias      = 0.027923254122414237
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:1f7,xorr:13
bias      = 0.028041491008171843
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:f7,xorr:13
bias      = 0.028042212267217904
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:37,xorr:13
bias      = 0.028052401031034228
speed     = 0.119 nsec / hash

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:b7,xorr:13
bias      = 0.028063876309399459
speed     = 0.119 nsec / hash

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:2f,xorr:13
bias      = 0.028193445258320359
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:77,xorr:13
bias      = 0.028212222184685023
speed     = 0.119 nsec / hash

./prospector -Eep xorr:17,qoa:14f3,xorr:18,qoa:35,xorr:13
bias      = 0.028497579736512155
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:14f5,xorr:18,qoa:37,xorr:13
bias      = 0.028905687415977436
speed     = 0.119 nsec / hash

./prospector -Eep xorr:17,qoa:4555,xorr:18,qoa:39,xorr:13
bias      = 0.029357735512000528
speed     = 0.123 nsec / hash

./prospector -Eep xorr:17,qoa:4555,xorr:18,qoa:37,xorr:13
bias      = 0.029433033006719567
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:4555,xorr:18,qoa:35,xorr:13
bias      = 0.029583151191119976
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:4555,xorr:18,qoa:3d,xorr:13
bias      = 0.029687625671096042
speed     = 0.119 nsec / hash

./prospector -Eep xorr:17,qoa:4555,xorr:18,qoa:4f,xorr:13
bias      = 0.02975690401037482
speed     = 0.119 nsec / hash

./prospector -Eep xorr:16,qoa:d23,xorr:18,qoa:7,xorr:13
bias      = 0.029879215498176764
speed     = 0.119 nsec / hash

./prospector -Eep xorr:17,qoa:5555,xorr:18,qoa:3d,xorr:13
bias      = 0.029992881657829599
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:df3,xorr:18,qoa:35,xorr:13
bias      = 0.029998121369236377
speed     = 0.117 nsec / hash

./prospector -Eep xorr:17,qoa:5555,xorr:18,qoa:2d,xorr:13
bias      = 0.030023600406948622
speed     = 0.117 nsec / hash

./prospector -Eep xorr:16,qoa:1423,xorr:18,qoa:7,xorr:13
bias      = 0.030942906466978472
speed     = 0.121 nsec / hash

./prospector -Eep xorr:17,qoa:9f3,xorr:18,qoa:35,xorr:13
bias      = 0.030993477898915007
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:10f3,xorr:18,qoa:35,xorr:13
bias      = 0.031030496427866316
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:5f3,xorr:18,qoa:35,xorr:13
bias      = 0.03153951018476308
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:6c83,xorr:18,qoa:1b3d,xorr:13
bias      = 0.03159441027605394
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:29f3,xorr:18,qoa:35,xorr:13
bias      = 0.031659194437886236
speed     = 0.120 nsec / hash

./prospector -Eep xorr:17,qoa:19f3,xorr:18,qoa:35,xorr:13
bias      = 0.031771220121820293
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:bf3,xorr:18,qoa:35,xorr:13
bias      = 0.032017389943570437
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:cf3,xorr:18,qoa:35,xorr:13
bias      = 0.032075470190102401
speed     = 0.118 nsec / hash

./prospector -Eep xorr:16,qoa:76c9,xorr:18,qoa:9f9,xorr:13
bias      = 0.032924386375746129
speed     = 0.118 nsec / hash

./prospector -Eep xorr:17,qoa:1865,xorr:18,qoa:2F,xorr:13
bias      = 0.033010319197599877
speed     = 0.117 nsec / hash

./prospector -Eep xorr:16,qoa:9f45,xorr:19,qoa:e91,xorr:13
bias      = 0.033059079942352701
speed     = 0.141 nsec / hash

./prospector -Eep xorr:16,qoa:2f75,xorr:18,qoa:39f,xorr:13
bias      = 0.033100874701374738
speed     = 0.142 nsec / hash

./prospector -Eep xorr:16,qoa:4509,xorr:18,qoa:491,xorr:13
bias      = 0.033845357091982269
speed     = 0.142 nsec / hash

./prospector -Eep xorr:17,qoa:7f15,xorr:18,qoa:6db,xorr:13
bias      = 0.034031864705608657
speed     = 0.142 nsec / hash

./prospector -Eep xorr:16,qoa:2e37,xorr:19,qoa:e41,xorr:13
bias      = 0.034127767806189716
speed     = 0.142 nsec / hash

./prospector -Eep xorr:17,qoa:25f1,xorr:18,qoa:1d,xorr:13
bias      = 0.034843959205068102
speed     = 0.119 nsec / hash

./prospector -Eep xorr:16,qoa:1501,xorr:18,qoa:bb9,xorr:13
bias      = 0.034886693335949868
speed     = 0.143 nsec / hash

./prospector -Eep xorr:16,qoa:aa5d,xorr:19,qoa:95,xorr:13
bias      = 0.035060747758997125
speed     = 0.144 nsec / hash

./prospector -Eep xorr:16,qoa:97,xorr:18,qoa:2bd,xorr:13
bias      = 0.035942157628005095
speed     = 0.143 nsec / hash

./prospector -Eep xorr:15,qoa:cfd3,xorr:18,qoa:19f5,xorr:13
bias      = 0.036119284404139765
speed     = 0.142 nsec / hash

./prospector -Eep xorr:16,qoa:49e3,xorr:17,qoa:179,xorr:13
bias      = 0.036397266308061241
speed     = 0.142 nsec / hash

./prospector -Eep xorr:16,qoa:a6c5,xorr:18,qoa:e9d,xorr:13
bias      = 0.037079086728575482
speed     = 0.142 nsec / hash

./prospector -Eep xorr:16,qoa:a26f,xorr:19,qoa:17b,xorr:13
bias      = 0.038785503009264005
speed     = 0.144 nsec / hash

/prospector -Eep xorr:16,qoa:168d,xorr:17,qoa:18d1,xorr:13
bias      = 0.038949476399362623
speed     = 0.141 nsec / hash

./prospector -Eep xorr:16,qoa:8697,xorr:15,qoa:409f,xorr:15
bias      = 0.039329847364410392
speed     = 0.118 nsec / hash

./prospector -Eep xorr:16,qoa:e411,xorr:18,qoa:79,xorr:13
bias      = 0.03945712367564698
speed     = 0.143 nsec / hash

./prospector -Eep xorr:16,qoa:6295,xorr:15,qoa:a91,xorr:15
bias      = 0.039683978647342522
speed     = 0.142 nsec / hash

./prospector -Eep xorr:16,qoa:909b,xorr:17,qoa:2237,xorr:13
bias      = 0.039871968806044815
speed     = 0.127 nsec / hash

./prospector -Eep xorr:16,qoa:7b19,xorr:17,qoa:a9f,xorr:13
bias      = 0.039965905878694599
speed     = 0.129 nsec / hash

./prospector -Eep xorr:16,qoa:99c9,xorr:17,qoa:34e3,xorr:13
bias      = 0.040406847871365829
speed     = 0.144 nsec / hash

./prospector -Eep xorr:16,qoa:5269,xorr:15,qoa:268d,xorr:15
bias      = 0.041633076276120451
speed     = 0.141 nsec / hash

./prospector -Eep xorr:16,qoa:cb83,xorr:15,qoa:0961,xorr:15
bias      = 0.042702648198309656
speed     = 0.143 nsec / hash

./prospector -Eep xorr:16,qoa:a4a7,xorr:15,qoa:621d,xorr:15
bias      = 0.043294553925893466
speed     = 0.138 nsec / hash

./prospector -Eep xorr:16,qoa:52a9,xorr:15,qoa:572b,xorr:15
bias      = 0.044935739248354971
speed     = 0.138 nsec / hash

./prospector -Eep xorr:16,qoa:22eb,xorr:15,qoa:a029,xorr:15
bias      = 0.049379680461121019
speed     = 0.128 nsec / hash

./prospector -Eep xorr:16,qoa:795,xorr:15,qoa:8ac7,xorr:15
bias      = 0.049852164987430482
speed     = 0.128 nsec / hash

./prospector -Eep xorr:16,qoa:6391,xorr:15,qoa:3c87,xorr:15
bias      = 0.051092778337090708
speed     = 0.126 nsec / hash
```

Compare to the current multiplication-only ones:

```
./prospector -Eep xorr:16,mul:b20332d3,xorr:15,mul:549a3597,xorr:15
bias      = 0.10075753534782024
speed     = 0.115 nsec / hash
```

Variant that does more work:

```
./prospector -q 28 -s -p xorr:16,qoa,xrot2,qoa,xrot2

./prospector -Eep xorr:15,qoa:2ff3,xrot2:12:19,qoa:31a3,xrot2:19:14
bias      = 0.019965318640376234
speed     = 0.132 nsec / hash

./prospector -Eep xorr:15,qoa:2ff3,xrot2:12:19,qoa:3163,xrot2:19:14
bias      = 0.020041991741968267
speed     = 0.132 nsec / hash

./prospector -Eep xorr:15,qoa:2ff3,xrot2:12:19,qoa:3165,xrot2:19:14
bias      = 0.020198769079679695
speed     = 0.132 nsec / hash

./prospector -Eep xorr:15,qoa:afd,xrot2:12:19,qoa:bad,xrot2:19:14
bias      = 0.020228232477912965
speed     = 0.132 nsec / hash

./prospector -Eep xorr:15,qoa:ff41,xrot2:12:27,qoa:aed5,xrot2:19:14
bias      = 0.021072750603730258
speed     = 0.131 nsec / hash

./prospector -Eep xorr:15,qoa:ff41,xrot2:12:27,qoa:aed7,xrot2:19:14
bias      = 0.021154493875184571
speed     = 0.133 nsec / hash

./prospector -Eep xorr:15,qoa:285,xrot2:12:27,qoa:aed5,xrot2:19:14
bias      = 0.021164723880609328
speed     = 0.133 nsec / hash

./prospector -Eep xorr:16,qoa:e4f3,xrot2:10:24,qoa:16c5,xrot2:7:17
bias      = 0.021205678350941923
speed     = 0.133 nsec / hash

./prospector -Eep xorr:16,qoa:64bb,xrot2:10:29,qoa:89eb,xrot2:20:13
bias      = 0.021479108829517202
speed     = 0.133 nsec / hash

./prospector -Eep xorr:16,qoa:e4f3,xrot2:8:24,qoa:16c5,xrot2:7:17
bias      = 0.021784566453100718
speed     = 0.135 nsec / hash

./prospector -Eep xorr:16,qoa:a529,xrot2:1:20,qoa:1eb7,xrot2:20:13
bias      = 0.021882584727842387
speed     = 0.133 nsec / hash

./prospector -Eep xrot2:8:27,qoa:7b63,xrot2:16:20,qoa:adcd,xrot2:2:17
bias      = 0.021884613973307016
speed     = 0.139 nsec / hash

./prospector -Eep xorr:16,qoa:a549,xrot2:1:20,qoa:1eb7,xrot2:20:13
bias      = 0.021917687694243675
speed     = 0.135 nsec / hash

./prospector -Eep xorr:16,qoa:BA57,xrot2:9:15,qoa:4d,xrot2:19:25
bias      = 0.023350931589340974
speed     = 0.158 nsec / hash
```