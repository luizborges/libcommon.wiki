

# Types:

* `arrayList_t` :

# Functions:

* **`arrayList *ArrayList_New();` :** Create a new ArrayList.
* **`arrayList *ArrayList_Get(const arrayList_t list, const int pos);` :** Get the value of list in that position.
* **`arrayList *ArrayList_Set(const arrayList_t list, const int pos, const void *content);` :** Create a new position, if this position does not exist in arrayList or update the content of position, if this position exists. Increase the length (size) of the arrayList, only if, the position is bigger (larger) or equal of the length (size) of the arrayList.
* **`void       ArrayList_Add(const arrayList_t list, const int pos, const void *content);` :** Create a new position in arrayList; if the position exists, insert a new content, the old content is put in the next position. Always increased the length (size) of the arrayList.
* **`arrayList *ArrayList_Del(const arrayList_t list, const int pos);` :** Delete the content of the position; the array has its size decreased.
* **`int        ArrayList_Len(const arrayList_t list);` :** return the length (size) of  the arrayList.
* **`void       ArrayList_End(const arrayList_t list);` :** delete, finalize the arrayList

# Examples:
