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

- 문자열 s[i~] 부분문자열 가져오기
```cpp
string newStr = str.c_str() + i;
```