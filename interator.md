cpp vector о векторах.


подключение вектора.
манипуляций с векторами:


подключение вектора.
`#include <vector>`

подключение интератора.
`#include <iterator>`
интератор также может использоватьца для других контенеров 

* insert(pos, values): вставляет список значений начиная с позиции, на которую указывает итератор pos
* insert(pos, begin, end): вставляет начиная с позиции, на которую указывает итератор pos, элементы из другого контейнера из диапазона между итераторами begin и end
* insert(pos, n, value): вставляет n элементов value начиная с позиции, на которую указывает итератор pos
* insert(pos, value): вставляет элемент value на позицию, на которую указывает итератор pos, аналогично функции emplace
* emplace(pos, value): вставляет элемент value на позицию, на которую указывает итератор pos
* erase(pos): удаляет элемент, на который указывает итератор p. Возвращает итератор на элемент, следующий после удаленного, или на конец контейнера, если удален последний элементerase(p): удаляет элемент, на который указывает итератор p. Возвращает итератор на элемент, следующий после удаленного, или на конец контейнера, если удален последний элемент
* erase(begin, end): удаляет элементы из диапазона, на начало и конец которого указывают итераторы begin и end. Возвращает итератор на элемент, следующий после последнего удаленного, или на конец контейнера, если удален последний элемент.
* pop_back(): удаляет последний элемент вектора.
* reserve(n): зарезервировать  n количество элементов.
*  size(): определяет размер вектора
* empty(): поверяет пуст ли вектор. 
* pop_back(): удаляет последний элемент в векторе.
* begin(): начало вектора.
* end(): конец вектора.
* clear(): удалить вектор.
* insert(): вставить элемент

`v.insert(v.end(), 4);` // вставить в конец



перебор вектора

***

    `for (auto it = v.begin(); it !=v.end(); ++it){ cout << "num:" << *it; }`

***

`vector<int>::iterator it;`

`it = myvector.begin();`

`myvector.erase(it);`

***

` for (auto i = myvector.begin(); i != myvector.end(); ++i) {  myvector.erase(i);  }`

***

`#include <iostream>`

`#include <vector>`

`using namespace std;`

`class q1{`

   `public:`

       `int countObject;`

   `q1(int countObject){`

       `cout<<"I LIVE ";cout<<countObject;<<endl;`

   `};`

`};`



`int main()`

`{`

   `vector <q1*> cubic(10);`

   `//cubic.reserve(10);`



   `for(int i = 0; i<10; i++)`

   `{`

       `cubic.push_back(new q1(i));`

   `}`

       `return 0`





`#include <iostream>`

`#include <vector>`

`using namespace std;`

 

`int main()`

`{`

   `vector<int> myvector{ 1, 2, 3, 4, 5 };`

   `vector<int>::iterator it; `

 

   `it = myvector.begin();`

   `myvector.erase(it);`

 

   `// Печать вектора`

   `for (auto it = myvector.begin(); it != myvector.end(); ++it) // перебор вектора.`

       `cout << ' ' << *it;`

   `return 0;`

`}`