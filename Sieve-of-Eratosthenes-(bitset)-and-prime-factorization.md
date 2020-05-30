## Sieve of Eratosthenes (bitset) and prime factorization

* 32 times faster due to the usage of std::bitset.
* Prime factorization: O(logN).

## Code
```c++
const int MAXSIEVE = 31622778;
bitset < MAXSIEVE > notComposite;
vector < int > prime;

ll countDivisors(ll x) {
    int res = 1 LL;
    for (int p: prime) {
        if (p * p * 1 LL > x) break;
        int cnt = 1 LL;
        while (x % p == 0) ++cnt, x /= p;
        res *= cnt;
    }
    if (x > 1) res *= 2 LL;
    return res;
}

void sieve() {
    notComposite.flip();
    for (int i = 2; i * i < MAXSIEVE; ++i)
        if (notComposite.test(i))
            for (int j = i * i; j < MAXSIEVE; j += i) notComposite.reset(j);
    for (int i = 2; i < MAXSIEVE; ++i)
        if (notComposite.test(i)) prime.emplace_back(i);
}
```