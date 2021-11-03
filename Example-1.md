```c++
#include <iostream>

int my_method(int x, int y){
    int result = 0;
    if (x < y) {
        result = x + y;
    } else if (x > y) {
        result = x - y;
    } else if (x == y) {
        result = x * y;
    } else {
        result = 100;
    }
    return result;
}

int main() {
    std::cout << "This is the example for sequential code" << std::endl;
    int answer = 0;
    answer = my_method(10, 20);
    std::cout << answer << std::endl;
    return 0;
}

/*
This is the example for sequential code
30
 */
```