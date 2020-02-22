# String
## scanf로 입력받기
### problem
```cpp
vector<string> s;
```
```txt
# input
abc
def
ghi
```
### solve
```cpp
vector<string> arr(N);
for (int i=0; i<N; i++){
  char s[101]; // max = 100
  scanf("%s", s);
  arr[i] = string(s);
}
```