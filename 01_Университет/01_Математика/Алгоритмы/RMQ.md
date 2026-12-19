Range minimum queries
$a_{1}. a_{2}, \dots a_{n}$
q запросов
min на отреках из ($a_{1}. a_{2}, \dots a_{n}$)
O(n) - по запросу

найдём min k, 2^k <= r - i + 1

Посчитаем минимум на всех отрезках длины 1, 2, 4, 8... 2^4

sparse table:
	(разряженная таблица)

O(n log n)
```
sk[k][j] // min на отрезке [i, i + 2^k - 1]
k = 0
st[0][i] = a[i] // Для любого j < k таблица
st[k][i] = min(st[k - 1][i], st[k - 1][i + 2^(k-1)])
//                                     1 << (k - 1)
ответ: min(st[k][i], st[k][r - 2^k + 1])
log[i] = floor(log_2 i)
log[i] = log[i/2] + 1 
```
![[Pasted image 20261027123848.png]]

Функция F (min) индепотентна - $\forall a F(a,a)=a$

