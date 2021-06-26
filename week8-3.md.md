# 網頁設計第八週練習筆記
## 印出 a..b 之間的質數
```
function isPrime(n) 
{
    if (n < 2) 
        return 0;
    for (var k=2; k * k <= n; k++)
        if (n % k == 0) 
            return 0;
    return 1;
}

function primeBetween(a, b) 
{
    for (var i=a; i<=b; i++)
        if (isPrime(i))
        console.log(i);
}

primeBetween(3, 15)