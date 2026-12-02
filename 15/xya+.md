
![+++](xya+.png)
```
def f(x,y,a):
    return (x < a) and (y < 3 * a) or (2 * x + y > 128)

for a in range(1,10000):
    if all(f(x,y,a) for x in range(1,1000) for y in range(1,1000)):
       print(a) 
       break
```
