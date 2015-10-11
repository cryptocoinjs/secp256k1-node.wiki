
Benchmarking: from private   
elliptic#from private x 1,099 ops/sec ±0.38% (193 runs sampled)   
secp256k1#from private x 24,757 ops/sec ±1.19% (187 runs sampled)   
------------------------
Fastest is secp256k1#from private  
========================
Benchmarking: sign  
elliptic#sign x 795 ops/sec ±2.79% (176 runs sampled)  
sjcl#sign x 93.44 ops/sec ±0.49% (160 runs sampled)   
openssl#sign x 2,221 ops/sec ±0.38% (191 runs sampled)   
ecdsa#sign x 43.06 ops/sec ±1.91% (113 runs sampled)   
secp256k1#sign x 14,896 ops/sec ±0.22% (194 runs sampled)  
------------------------
Fastest is secp256k1#sign
========================
Benchmarking: verify   
elliptic#verify x 350 ops/sec ±0.41% (180 runs sampled)   
sjcl#verify x 79.57 ops/sec ±0.15% (137 runs sampled)   
openssl#verify x 1,915 ops/sec ±2.60% (182 runs sampled)   
ecdsa#verify x 30.43 ops/sec ±1.04% (106 runs sampled)   
secp256k1#verify x 11,564 ops/sec ±1.78% (176 runs sampled)   
------------------------
Fastest is secp256k1#verify
========================
