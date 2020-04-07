# String

- 공백 입력

```cpp
string str;
getline(cin, str);
```

- scanf로 입력받기
```cpp
vector<string> s;

vector<string> arr(N);
for (int i=0; i<N; i++){
  char s[101]; // max = 100
  scanf("%s", s);
  arr[i] = string(s);
}
```