## News

* Test today

Write a decode function that is able to decode a string that has been encoded
using the following function.


```python
import base64

test_string = "gbnUyI_SxunR5YPR1tfbhdPI4-CF683Rg4_k1OnSdsvUjYXu1NfIj43a54WMg9DbyZeF4dbU0YXfzt-Dj43K8Mrfbejc2pfY2Mjf4YXg04yDj9zTl4WMyeHWydjedsTd0YXrzdXWj43O6oWMg-jc2umF39jh3dfg2NFt"

def encode(key, clear):
    enc = []
    for i in range(len(clear)):
        key_c = key[i % len(key)]
        enc_c = chr((ord(clear[i]) + ord(key_c)) % 256)
        enc.append(enc_c)
    return base64.urlsafe_b64encode("".join(enc))
```

### SoloLearn

Sketch UI prototypes for mileage tracker
