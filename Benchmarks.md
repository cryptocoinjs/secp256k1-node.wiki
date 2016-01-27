
# Benchmarking: from private   

| What | ops/sec | variance | runs sampled |
| ------------- | -------------:| -----:| ---: |
| elliptic#from private | 1,099.00 | ±0.38% | 193  |
| secp256k1#from private | 24,757.00 | ±1.19% | 187 |

Fastest is secp256k1#from private  


# Benchmarking: sign  

| What | ops/sec | variance | runs sampled |
| ------------- | -------------:| -----:| ---: |
| elliptic#sign | 795.00  | ±2.79% | 176 |
| sjcl#sign | 93.44 | ±0.49% | 160 |
| openssl#sign | 2,221.00 | ±0.38% | 191 |
| ecdsa#sign | 43.06 | ±1.91% | 113 |
| secp256k1#sign | 14,896.00 | ±0.22% | 194 |

Fastest is secp256k1#sign


# Benchmarking: verify   

| What | ops/sec | variance | runs sampled |
| ------------- | -------------:| -----:| ---: |
| elliptic#verify | 350.00 | ±0.41% | 180 |
| sjcl#verify | 79.57 | ±0.15% | 137 |
| openssl#verify | 1,915.00 | ±2.60% | 182 |
| ecdsa#verify | 30.43 | ±1.04% | 106 |
| secp256k1#verify | 11,564.00 | ±1.78% | 176 |

Fastest is secp256k1#verify
