## [Associative Array](https://en.wikipedia.org/wiki/Associative_array)

An Associative Array stores items by key rather than by index.
Like sets, associative arrays are usually implemented using either binary search
trees or hashes, and keys for an associative array follow the same rules as
items for sets.

Associative arrays are used for fast lookup of an object based on its key,
or for implementing a sparse array (an array where not all indeces have values).

For example, say you are implementing a GPA calculator using the above `Student`
structure.
You first read a list of student names, followed by (name, grade) pairs.
You might first construct a `Student` object for each student, storing each in
an associative array using the name as the key.
Then, you would read a (name, grade) pair, use the name to lookup the `Student`
object, then modify the struct.

C++:

```C++
map<string, Student*> students;
for(int i = 0; i < numStudents; i++){
    string name;
    getline(cin, name);
    Student *s = new Student(name);
    students.insert(make_pair(name, s));
}
while( !cin.eof() ){
    string name;  getline(cin, name);
    string grade; getline(cin, grade);
    Student *s = students[name];
    //...
}
```


Java:

```Java
Map<String, Student> students = new HashMap<>();
for(int i = 0; i < numStudents; i++){
    String name = in.nextLine();
    Student s = new Student(name);
    students.put(name, s);
}
while(in.hasNext()){
    String name = in.nextLine();
    String grade = in.nextLine();
    Student s = students.get(name);
    //...
}
```


- [C++ tree map](http://www.cplusplus.com/reference/map/map/)
- [C++11 hash map](http://www.cplusplus.com/reference/unordered_map/unordered_map/)
- [Java TreeMap](http://docs.oracle.com/javase/7/docs/api/java/util/TreeMap.html)
- [Java HashMap](http://docs.oracle.com/javase/7/docs/api/java/util/HashMap.html)



