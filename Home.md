# Helper-Go: Complete Function Reference

## Functions

---

## Array Helper Functions

### Accessible

Menentukan apakah nilai yang diberikan dapat diakses sebagai array.

**Signature:**
```go
func Accessible(value interface{}) bool
```

**Parameters:**
- `value`: Nilai yang akan dicek

**Returns:**
- `bool`: true jika dapat diakses sebagai array, false jika tidak

**Example:**
```go
slice := []int{1, 2, 3}
fmt.Println(arr.Accessible(slice)) // Output: true

mapData := map[string]interface{}{"key": "value"}
fmt.Println(arr.Accessible(mapData)) // Output: true

fmt.Println(arr.Accessible(nil)) // Output: false
```

---

### Add

Menambahkan elemen ke array menggunakan dot notation jika belum ada.

**Signature:**
```go
func Add(array map[string]interface{}, key string, value interface{}) map[string]interface{}
```

**Parameters:**
- `array`: Map target
- `key`: Kunci dengan dot notation
- `value`: Nilai yang akan ditambahkan

**Returns:**
- `map[string]interface{}`: Map yang sudah dimodifikasi

**Example:**
```go
data := map[string]interface{}{"user": map[string]interface{}{"name": "John"}}
arr.Add(data, "user.age", 30)
fmt.Println(data) // Output: user.age ditambahkan sebagai 30

arr.Add(data, "user.name", "Jane") // Tidak akan overwrite yang sudah ada
fmt.Println(data) // Output: user.name tetap "John"
```

---

### Collapse

Menghancurkan array of arrays menjadi satu array.

**Signature:**
```go
func Collapse(arrays interface{}) []interface{}
```

**Parameters:**
- `arrays`: Array multidimensi

**Returns:**
- `[]interface{}`: Array yang sudah dihancurkan

**Example:**
```go
nested := []interface{}{
    []interface{}{1, 2},
    []interface{}{3, 4},
    []interface{}{5, 6},
}
result := arr.Collapse(nested)
fmt.Println(result) // Output: [1 2 3 4 5 6]
```

---

### CrossJoin

Melakukan cross join pada array, mengembalikan semua kemungkinan permutasi.

**Signature:**
```go
func CrossJoin(arrays ...[]interface{}) [][]interface{}
```

**Parameters:**
- `arrays`: Array-array yang akan di-cross join

**Returns:**
- `[][]interface{}`: Array hasil cross join

**Example:**
```go
arr1 := []interface{}{"a", "b"}
arr2 := []interface{}{1, 2}
result := arr.CrossJoin(arr1, arr2)
fmt.Println(result) // Output: [[a 1] [a 2] [b 1] [b 2]]
```

---

### Divide

Membagi array menjadi dua array: kunci dan nilai.

**Signature:**
```go
func Divide(array map[string]interface{}) ([]string, []interface{})
```

**Parameters:**
- `array`: Map yang akan dibagi

**Returns:**
- `([]string, []interface{})`: Tuple berisi kunci dan nilai

**Example:**
```go
data := map[string]interface{}{
    "name": "John",
    "age": 30,
    "city": "NYC",
}
keys, values := arr.Divide(data)
fmt.Println(keys)   // Output: [name age city]
fmt.Println(values)  // Output: [John 30 NYC]
```

---

### Dot

Memflatten array asosiatif multidimensi dengan titik.

**Signature:**
```go
func Dot(array map[string]interface{}, prepend string) map[string]interface{}
```

**Parameters:**
- `array`: Map multidimensi
- ` prepend`: Prefiks untuk kunci (opsional)

**Returns:**
- `map[string]interface{}`: Map yang sudah diflatten

**Example:**
```go
data := map[string]interface{}{
    "user": map[string]interface{}{
        "name": "John",
        "address": map[string]interface{}{
            "city": "NYC",
            "zip": "10001",
        },
    },
}
result := arr.Dot(data, "")
fmt.Println(result) // Output: map[user.name:John user.address.city:NYC user.address.zip:10001]
```

---

### Undot

Mengkonversi array dot notation yang sudah diflatten menjadi array yang diperluas.

**Signature:**
```go
func Undot(array map[string]interface{}) map[string]interface{}
```

**Parameters:**
- `array`: Map dengan dot notation

**Returns:**
- `map[string]interface{}`: Map yang sudah diperluas

**Example:**
```go
flat := map[string]interface{}{
    "user.name": "John",
    "user.age": 30,
    "user.address.city": "NYC",
}
result := arr.Undot(flat)
fmt.Println(result) // Output: Struktur nested yang diperluas
```

---

### Except

Mengambil semua item array kecuali kunci yang ditentukan.

**Signature:**
```go
func Except(array map[string]interface{}, keys []string) map[string]interface{}
```

**Parameters:**
- `array`: Map sumber
- `keys`: Kunci-kunci yang akan dikecualikan

**Returns:**
- `map[string]interface{}`: Map tanpa kunci yang dikecualikan

**Example:**
```go
data := map[string]interface{}{
    "name": "John",
    "age": 30,
    "email": "john@example.com",
    "password": "secret",
}
result := arr.Except(data, []string{"password", "email"})
fmt.Println(result) // Output: map[name:John age:30]
```

---

### Exists

Memeriksa apakah kunci ada dalam array.

**Signature:**
```go
func Exists(array map[string]interface{}, key string) bool
```

**Parameters:**
- `array`: Map yang akan dicek
- `key`: Kunci yang dicari

**Returns:**
- `bool`: true jika kunci ada, false jika tidak

**Example:**
```go
data := map[string]interface{}{
    "name": "John",
    "age": 30,
}
fmt.Println(arr.Exists(data, "name"))  // Output: true
fmt.Println(arr.Exists(data, "email")) // Output: false
```

---

### First

Mengembalikan elemen pertama yang memenuhi kondisi.

**Signature:**
```go
func First(array interface{}, callback func(interface{}) bool, defaultValue interface{}) interface{}
```

**Parameters:**
- `array`: Array sumber
- `callback`: Fungsi kondisi (opsional, bisa nil)
- `defaultValue`: Nilai default jika tidak ditemukan

**Returns:**
- `interface{}`: Elemen pertama yang ditemukan atau nilai default

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result := arr.First(numbers, func(n interface{}) bool {
    return n.(int) > 3
}, nil)
fmt.Println(result) // Output: 4

// Tanpa kondisi
result2 := arr.First(numbers, nil, "default")
fmt.Println(result2) // Output: 1
```

---

### Last

Mengembalikan elemen terakhir yang memenuhi kondisi.

**Signature:**
```go
func Last(array interface{}, callback func(interface{}) bool, defaultValue interface{}) interface{}
```

**Parameters:**
- `array`: Array sumber
- `callback`: Fungsi kondisi (opsional, bisa nil)
- `defaultValue`: Nilai default jika tidak ditemukan

**Returns:**
- `interface{}`: Elemen terakhir yang ditemukan atau nilai default

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result := arr.Last(numbers, func(n interface{}) bool {
    return n.(int) < 4
}, nil)
fmt.Println(result) // Output: 3
```

---

### Take

Mengambil item pertama atau terakhir dari array.

**Signature:**
```go
func Take(array []interface{}, limit int) []interface{}
```

**Parameters:**
- `array`: Array sumber
- `limit`: Jumlah item yang diambil (negatif untuk mengambil dari belakang)

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result := arr.Take(numbers, 3)
fmt.Println(result) // Output: [1 2 3]

result2 := arr.Take(numbers, -2) // 2 terakhir
fmt.Println(result2) // Output: [4 5]
```

---

### Flatten

Memperflat array multidimensi.

**Signature:**
```go
func Flatten(array interface{}, depth int) []interface{}
```

**Parameters:**
- `array`: Array multidimensi
- `depth`: Kedalaman flatten (-1 untuk unlimited)

**Returns:**
- `[]interface{}`: Array yang sudah diperflat

**Example:**
```go
nested := []interface{}{
    []interface{}{1, 2},
    []interface{}{3, 4},
    5,
}
result := arr.Flatten(nested, -1)
fmt.Println(result) // Output: [1 2 3 4 5]
```

---

### Forget

Menghapus item array menggunakan dot notation.

**Signature:**
```go
func Forget(array map[string]interface{}, keys []string)
```

**Parameters:**
- `array`: Map target
- `keys`: Kunci-kunci yang akan dihapus

**Returns:**
- `void`: Tidak ada nilai retorno

**Example:**
```go
data := map[string]interface{}{
    "user": map[string]interface{}{
        "name": "John",
        "age": 30,
    },
}
arr.Forget(data, []string{"user.age"})
fmt.Println(data) // Output: user.age dihapus
```

---

### Get

Mengambil item menggunakan dot notation.

**Signature:**
```go
func Get(array map[string]interface{}, key string, defaultValue interface{}) interface{}
```

**Parameters:**
- `array`: Map sumber
- `key`: Kunci dengan dot notation
- `defaultValue`: Nilai default jika kunci tidak ditemukan

**Returns:**
- `interface{}`: Nilai yang ditemukan atau nilai default

**Example:**
```go
data := map[string]interface{}{
    "user": map[string]interface{}{
        "name": "John",
        "age": 30,
    },
}
name := arr.Get(data, "user.name", "Unknown")
fmt.Println(name) // Output: John

age := arr.Get(data, "user.age", 0)
fmt.Println(age) // Output: 30
```

---

### Has

Memeriksa apakah semua item ada menggunakan dot notation.

**Signature:**
```go
func Has(array map[string]interface{}, keys []string) bool
```

**Parameters:**
- `array`: Map sumber
- `keys`: Kunci-kunci yang akan dicek

**Returns:**
- `bool`: true jika semua kunci ada, false jika tidak

**Example:**
```go
data := map[string]interface{}{
    "user": map[string]interface{}{
        "name": "John",
        "age": 30,
    },
}
result := arr.Has(data, []string{"user.name", "user.age"})
fmt.Println(result) // Output: true

result2 := arr.Has(data, []string{"user.name", "user.email"})
fmt.Println(result2) // Output: false
```

---

### HasOne

Memeriksa apakah satu kunci ada menggunakan dot notation.

**Signature:**
```go
func HasOne(array map[string]interface{}, key string) bool
```

**Parameters:**
- `array`: Map sumber
- `key`: Kunci yang akan dicek

**Returns:**
- `bool`: true jika kunci ada, false jika tidak

**Example:**
```go
data := map[string]interface{}{
    "user": map[string]interface{}{
        "name": "John",
    },
}
fmt.Println(arr.HasOne(data, "user.name")) // Output: true
fmt.Println(arr.HasOne(data, "user.email")) // Output: false
```

---

### HasAny

Memeriksa apakah ada kunci yang exist menggunakan dot notation.

**Signature:**
```go
func HasAny(array map[string]interface{}, keys []string) bool
```

**Parameters:**
- `array`: Map sumber
- `keys`: Kunci-kunci yang akan dicek

**Returns:**
- `bool`: true jika ada kunci yang ada, false jika tidak ada

**Example:**
```go
data := map[string]interface{}{
    "user": map[string]interface{}{
        "name": "John",
    },
}
fmt.Println(arr.HasAny(data, []string{"user.name", "user.email"})) // Output: true
fmt.Println(arr.HasAny(data, []string{"user.email", "user.phone"})) // Output: false
```

---

### IsAssoc

Menentukan apakah array adalah asosiatif.

**Signature:**
```go
func IsAssoc(array interface{}) bool
```

**Parameters:**
- `array`: Array yang akan dicek

**Returns:**
- `bool`: true jika asosiatif, false jika tidak

**Example:**
```go
mapData := map[string]interface{}{"key": "value"}
slice := []interface{}{1, 2, 3}
fmt.Println(arr.IsAssoc(mapData)) // Output: true
fmt.Println(arr.IsAssoc(slice))  // Output: false
```

---

### IsList

Menentukan apakah array adalah list.

**Signature:**
```go
func IsList(array interface{}) bool
```

**Parameters:**
- `array`: Array yang akan dicek

**Returns:**
- `bool`: true jika list, false jika tidak

**Example:**
```go
slice := []interface{}{1, 2, 3}
mapData := map[string]interface{}{"key": "value"}
fmt.Println(arr.IsList(slice))  // Output: true
fmt.Println(arr.IsList(mapData)) // Output: false
```

---

### Join

Menggabungkan item array dengan string.

**Signature:**
```go
func Join(array []string, glue, finalGlue string) string
```

**Parameters:**
- `array`: Array string
- `glue`: Pemisah antar item
- `finalGlue`: Pemisah untuk item terakhir

**Returns:**
- `string`: String hasil penggabungan

**Example:**
```go
items := []string{"apple", "banana", "cherry"}
result := arr.Join(items, ", ", " and ")
fmt.Println(result) // Output: "apple, banana and cherry"
```

---

### KeyBy

Membuat array dikunci oleh field atau callback.

**Signature:**
```go
func KeyBy(array []interface{}, keyBy interface{}) map[string]interface{}
```

**Parameters:**
- `array`: Array sumber
- `keyBy`: Field name atau fungsi callback

**Returns:**
- `map[string]interface{}`: Map hasil keying

**Example:**
```go
users := []interface{}{
    map[string]interface{}{"id": 1, "name": "John"},
    map[string]interface{}{"id": 2, "name": "Jane"},
}
result := arr.KeyBy(users, "id")
fmt.Println(result) // Output: map[1:{id:1 name:John} 2:{id:2 name:Jane}]
```

---

### PrependKeysWith

Menambahkan prefiks ke nama kunci array asosiatif.

**Signature:**
```go
func PrependKeysWith(array map[string]interface{}, prependWith string) map[string]interface{}
```

**Parameters:**
- `array`: Map sumber
- `prependWith`: String prefiks

**Returns:**
- `map[string]interface{}`: Map dengan kunci yang sudah ditambah prefiks

**Example:**
```go
data := map[string]interface{}{
    "name": "John",
    "age": 30,
}
result := arr.PrependKeysWith(data, "user_")
fmt.Println(result) // Output: map[user_name:John user_age:30]
```

---

### Only

Mengambil subset item dari array.

**Signature:**
```go
func Only(array map[string]interface{}, keys []string) map[string]interface{}
```

**Parameters:**
- `array`: Map sumber
- `keys`: Kunci-kunci yang akan diambil

**Returns:**
- `map[string]interface{}`: Map dengan kunci yang dipilih

**Example:**
```go
data := map[string]interface{}{
    "name": "John",
    "age": 30,
    "email": "john@example.com",
}
result := arr.Only(data, []string{"name", "email"})
fmt.Println(result) // Output: map[name:John email:john@example.com]
```

---

### Select

Memilih nilai dari array of maps.

**Signature:**
```go
func Select(array []interface{}, keys []string) []map[string]interface{}
```

**Parameters:**
- `array`: Array maps
- `keys`: Kunci-kunci yang akan dipilih

**Returns:**
- `[]map[string]interface{}`: Array maps dengan kunci yang dipilih

**Example:**
```go
users := []interface{}{
    map[string]interface{}{"name": "John", "age": 30, "city": "NYC"},
    map[string]interface{}{"name": "Jane", "age": 25, "city": "LA"},
}
result := arr.Select(users, []string{"name", "age"})
fmt.Println(result) // Output: Array of maps dengan hanya name dan age
```

---

### Pluck

Mengambil nilai dari array.

**Signature:**
```go
func Pluck(array []interface{}, value string, key string) map[string]interface{}
```

**Parameters:**
- `array`: Array maps
- `value`: Field yang akan diambil
- `key`: Field untuk kunci (opsional)

**Returns:**
- `map[string]interface{}`: Map hasil pluck

**Example:**
```go
users := []interface{}{
    map[string]interface{}{"id": 1, "name": "John", "age": 30},
    map[string]interface{}{"id": 2, "name": "Jane", "age": 25},
}
result := arr.Pluck(users, "name", "id")
fmt.Println(result) // Output: map[1:John 2:Jane]
```

---

### Map

Menjalankan map pada setiap item array.

**Signature:**
```go
func Map(array []interface{}, callback func(interface{}) interface{}) []interface{}
```

**Parameters:**
- `array`: Array sumber
- `callback`: Fungsi transformasi

**Returns:**
- `[]interface{}`: Array hasil transformasi

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result := arr.Map(numbers, func(n interface{}) interface{} {
    return n.(int) * 2
})
fmt.Println(result) // Output: [2 4 6 8 10]
```

---

### MapWithKeys

Menjalankan map asosiatif pada setiap item.

**Signature:**
```go
func MapWithKeys(array []interface{}, callback func(interface{}) map[string]interface{}) map[string]interface{}
```

**Parameters:**
- `array`: Array sumber
- `callback`: Fungsi yang mengembalikan map

**Returns:**
- `map[string]interface{}`: Map hasil

**Example:**
```go
users := []interface{}{
    map[string]interface{}{"id": 1, "name": "John"},
    map[string]interface{}{"id": 2, "name": "Jane"},
}
result := arr.MapWithKeys(users, func(u interface{}) map[string]interface{} {
    user := u.(map[string]interface{})
    return map[string]interface{}{
        user["name"].(string): user["id"],
    }
})
fmt.Println(result) // Output: map[John:1 Jane:2]
```

---

### MapSpread

Menjalankan map pada chunk nested.

**Signature:**
```go
func MapSpread(array [][]interface{}, callback func(...interface{}) interface{}) []interface{}
```

**Parameters:**
- `array`: Array of arrays
- `callback`: Fungsi yang menerima multiple args

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
chunks := [][]interface{}{
    {"a", 1},
    {"b", 2},
}
result := arr.MapSpread(chunks, func(key interface{}, value interface{}) interface{} {
    return fmt.Sprintf("%s-%d", key, value)
})
fmt.Println(result) // Output: [a-1 b-2]
```

---

### Prepend

Menambahkan item di awal array.

**Signature:**
```go
func Prepend(array []interface{}, value interface{}, key ...string) []interface{}
```

**Parameters:**
- `array`: Array sumber
- `value`: Nilai yang akan ditambahkan
- `key`: Parameter opsional (tidak digunakan)

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
numbers := []interface{}{2, 3, 4}
result := arr.Prepend(numbers, 1)
fmt.Println(result) // Output: [1 2 3 4]
```

---

### Pull

Mengambil nilai dan menghapusnya dari array.

**Signature:**
```go
func Pull(array map[string]interface{}, key string, defaultValue interface{}) interface{}
```

**Parameters:**
- `array`: Map sumber
- `key`: Kunci yang akan diambil dan dihapus
- `defaultValue`: Nilai default jika kunci tidak ditemukan

**Returns:**
- `interface{}`: Nilai yang diambil

**Example:**
```go
data := map[string]interface{}{
    "name": "John",
    "age": 30,
}
value := arr.Pull(data, "age", 0)
fmt.Println(value) // Output: 30
fmt.Println(data)  // Output: map[name:John] (age dihapus)
```

---

### Query

Mengkonversi array menjadi query string.

**Signature:**
```go
func Query(array map[string]interface{}) string
```

**Parameters:**
- `array`: Map yang akan dikonversi

**Returns:**
- `string`: Query string

**Example:**
```go
data := map[string]interface{}{
    "name": "John",
    "age": 30,
    "city": "NYC",
}
result := arr.Query(data)
fmt.Println(result) // Output: "age=30&city=NYC&name=John"
```

---

### Random

Mengambil nilai random dari array.

**Signature:**
```go
func Random(array []interface{}, number int, preserveKeys bool) (interface{}, error)
```

**Parameters:**
- `array`: Array sumber
- `number`: Jumlah item yang diambil
- `preserveKeys`: Apakah mempertahankan kunci

**Returns:**
- `interface{}`: Hasil random (array atau single value)
- `error`: Error jika terjadi

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result, _ := arr.Random(numbers, 3, false)
fmt.Println(result) // Output: 3 angka random

result2, _ := arr.Random(numbers, 1, false)
fmt.Println(result2) // Output: 1 angka random
```

---

### Set

Mengatur item array menggunakan dot notation.

**Signature:**
```go
func Set(array map[string]interface{}, key string, value interface{}) map[string]interface{}
```

**Parameters:**
- `array`: Map target
- `key`: Kunci dengan dot notation
- `value`: Nilai yang akan diatur

**Returns:**
- `map[string]interface{}`: Map yang sudah dimodifikasi

**Example:**
```go
data := map[string]interface{}{}
arr.Set(data, "user.name", "John")
arr.Set(data, "user.age", 30)
fmt.Println(data) // Output: map[user:map[age:30 name:John]]
```

---

### Shuffle

Mengacak array.

**Signature:**
```go
func Shuffle(array []interface{}) []interface{}
```

**Parameters:**
- `array`: Array yang akan diacak

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result := arr.Shuffle(numbers)
fmt.Println(result) // Output: Urutan random dari numbers
```

---

### Sort

Mengurutkan array menggunakan callback.

**Signature:**
```go
func Sort(array []interface{}, callback func(interface{}, interface{}) bool) []interface{}
```

**Parameters:**
- `array`: Array yang akan diurutkan
- `callback`: Fungsi perbandingan

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
numbers := []interface{}{5, 2, 8, 1, 9}
result := arr.Sort(numbers, func(a, b interface{}) bool {
    return a.(int) < b.(int) // ascending
})
fmt.Println(result) // Output: [1 2 5 8 9]
```

---

### SortDesc

Mengurutkan array secara descending.

**Signature:**
```go
func SortDesc(array []interface{}, callback func(interface{}, interface{}) bool) []interface{}
```

**Parameters:**
- `array`: Array yang akan diurutkan
- `callback`: Fungsi perbandingan

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result := arr.SortDesc(numbers, func(a, b interface{}) bool {
    return a.(int) < b.(int)
})
fmt.Println(result) // Output: [5 4 3 2 1]
```

---

### SortRecursive

Mengurutkan array secara rekursif.

**Signature:**
```go
func SortRecursive(array map[string]interface{}, descending bool) map[string]interface{}
```

**Parameters:**
- `array`: Map yang akan diurutkan
- `descending`: Apakah mengurutkan descending

**Returns:**
- `map[string]interface{}`: Map hasil

**Example:**
```go
data := map[string]interface{}{
    "c": map[string]interface{}{
        "b": 2,
        "a": 1,
    },
    "d": 3,
    "a": 1,
}
result := arr.SortRecursive(data, false)
fmt.Println(result) // Output: Array yang diurutkan secara rekursif
```

---

### SortRecursiveDesc

Mengurutkan secara rekursif descending.

**Signature:**
```go
func SortRecursiveDesc(array map[string]interface{}) map[string]interface{}
```

**Parameters:**
- `array`: Map yang akan diurutkan

**Returns:**
- `map[string]interface{}`: Map hasil

**Example:**
```go
result := arr.SortRecursiveDesc(data)
fmt.Println(result) // Output: Array yang diurutkan secara rekursif descending
```

---

### ToCssClasses

Mengkompilasi kelas menjadi daftar CSS class.

**Signature:**
```go
func ToCssClasses(array map[string]interface{}) string
```

**Parameters:**
- `array`: Map dengan class dan constraint

**Returns:**
- `string`: String CSS class

**Example:**
```go
classes := map[string]interface{}{
    "btn": true,
    "btn-primary": true,
    "btn-disabled": false,
}
result := arr.ToCssClasses(classes)
fmt.Println(result) // Output: "btn btn-primary"
```

---

### ToCssStyles

Mengkompilasi style menjadi daftar CSS style.

**Signature:**
```go
func ToCssStyles(array map[string]interface{}) string
```

**Parameters:**
- `array`: Map dengan style dan constraint

**Returns:**
- `string`: String CSS style

**Example:**
```go
styles := map[string]interface{}{
    "color": "red",
    "font-size": "14px",
    "display": "",
}
result := arr.ToCssStyles(styles)
fmt.Println(result) // Output: "color:red;font-size:14px;"
```

---

### Where

Memfilter array menggunakan callback.

**Signature:**
```go
func Where(array []interface{}, callback func(interface{}) bool) []interface{}
```

**Parameters:**
- `array`: Array sumber
- `callback`: Fungsi kondisi

**Returns:**
- `[]interface{}`: Array hasil filter

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5, 6}
result := arr.Where(numbers, func(n interface{}) bool {
    return n.(int)%2 == 0
})
fmt.Println(result) // Output: [2 4 6]
```

---

### Reject

Memfilter array menggunakan negasi callback.

**Signature:**
```go
func Reject(array []interface{}, callback func(interface{}) bool) []interface{}
```

**Parameters:**
- `array`: Array sumber
- `callback`: Fungsi kondisi

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
numbers := []interface{}{1, 2, 3, 4, 5}
result := arr.Reject(numbers, func(n interface{}) bool {
    return n.(int) > 3
})
fmt.Println(result) // Output: [1 2 3]
```

---

### WhereNotNull

Memfilter item dimana nilai tidak null.

**Signature:**
```go
func WhereNotNull(array []interface{}) []interface{}
```

**Parameters:**
- `array`: Array sumber

**Returns:**
- `[]interface{}`: Array tanpa nilai null

**Example:**
```go
numbers := []interface{}{1, nil, 3, nil, 5}
result := arr.WhereNotNull(numbers)
fmt.Println(result) // Output: [1 3 5]
```

---

### Wrap

Membungkus nilai dalam array jika belum array.

**Signature:**
```go
func Wrap(value interface{}) []interface{}
```

**Parameters:**
- `value`: Nilai yang akan dibungkus

**Returns:**
- `[]interface{}`: Array hasil

**Example:**
```go
single := 5
array := []interface{}{1, 2, 3}
result1 := arr.Wrap(single)
fmt.Println(result1) // Output: [5]

result2 := arr.Wrap(array)
fmt.Println(result2) // Output: [1 2 3]
```

---

## String Helper Functions

### After

Mengembalikan sisa string setelah pertama kali muncul.

**Signature:**
```go
func After(subject, search string) string
```

**Parameters:**
- `subject`: String sumber
- `search`: String yang dicari

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World, Go!"
result := str.After(text, ",")
fmt.Println(result) // Output: " Go!"
```

---

### AfterLast

Mengembalikan sisa string setelah terakhir kali muncul.

**Signature:**
```go
func AfterLast(subject, search string) string
```

**Parameters:**
- `subject`: String sumber
- `search`: String yang dicari

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World, Hello Go"
result := str.AfterLast(text, "Hello")
fmt.Println(result) // Output: " Go"
```

---

### Before

Mengembalikan bagian sebelum pertama kali muncul.

**Signature:**
```go
func Before(subject, search string) string
```

**Parameters:**
- `subject`: String sumber
- `search`: String yang dicari

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World, Go!"
result := str.Before(text, ",")
fmt.Println(result) // Output: "Hello World"
```

---

### BeforeLast

Mengembalikan bagian sebelum terakhir kali muncul.

**Signature:**
```go
func BeforeLast(subject, search string) string
```

**Parameters:**
- `subject`: String sumber
- `search`: String yang dicari

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World, Hello Go"
result := str.BeforeLast(text, "Hello")
fmt.Println(result) // Output: "Hello World, "
```

---

### Between

Mengembalikan bagian di antara dua nilai.

**Signature:**
```go
func Between(subject, from, to string) string
```

**Parameters:**
- `subject`: String sumber
- `from`: String awal
- `to`: String akhir

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello [World] Test"
result := str.Between(text, "[", "]")
fmt.Println(result) // Output: "World"
```

---

### BetweenFirst

Mengembalikan bagian terkecil di antara dua nilai.

**Signature:**
```go
func BetweenFirst(subject, from, to string) string
```

**Parameters:**
- `subject`: String sumber
- `from`: String awal
- `to`: String akhir

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello [World] Test [Again]"
result := str.BetweenFirst(text, "[", "]")
fmt.Println(result) // Output: "World"
```

---

### Camel

Mengkonversi ke camel case.

**Signature:**
```go
func Camel(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "hello_world_test"
result := str.Camel(text)
fmt.Println(result) // Output: "helloWorldTest"
```

---

### CharAt

Mengembalikan karakter pada indeks tertentu.

**Signature:**
```go
func CharAt(subject string, index int) (string, bool)
```

**Parameters:**
- `subject`: String sumber
- `index`: Indeks karakter

**Returns:**
- `(string, bool)`: Tuple berisi karakter dan status success

**Example:**
```go
text := "Hello"
char, ok := str.CharAt(text, 1)
fmt.Println(char, ok) // Output: "e" true

char2, ok2 := str.CharAt(text, -1)
fmt.Println(char2, ok2) // Output: "o" true
```

---

### ChopStart

Menghapus string dari awal jika ada.

**Signature:**
```go
func ChopStart(subject string, needles ...string) string
```

**Parameters:**
- `subject`: String sumber
- `needles`: String yang akan dihapus

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "HelloWorld"
result := str.ChopStart(text, "Hello")
fmt.Println(result) // Output: "World"

result2 := str.ChopStart(text, "Hi")
fmt.Println(result2) // Output: "HelloWorld" (tidak berubah)
```

---

### ChopEnd

Menghapus string dari akhir jika ada.

**Signature:**
```go
func ChopEnd(subject string, needles ...string) string
```

**Parameters:**
- `subject`: String sumber
- `needles`: String yang akan dihapus

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "HelloWorld"
result := str.ChopEnd(text, "World")
fmt.Println(result) // Output: "Hello"

result2 := str.ChopEnd(text, "Hi")
fmt.Println(result2) // Output: "HelloWorld" (tidak berubah)
```

---

### Contains

Memeriksa apakah string mengandung substring.

**Signature:**
```go
func Contains(haystack string, needles []string, ignoreCase bool) bool
```

**Parameters:**
- `haystack`: String sumber
- `needles`: Array substring yang dicari
- `ignoreCase`: Apakah case insensitive

**Returns:**
- `bool`: true jika mengandung, false jika tidak

**Example:**
```go
text := "Hello World"
result := str.Contains(text, []string{"World", "Test"}, false)
fmt.Println(result) // Output: true

result2 := str.Contains(text, []string{"world"}, false)
fmt.Println(result2) // Output: false (case sensitive)

result3 := str.Contains(text, []string{"world"}, true)
fmt.Println(result3) // Output: true (case insensitive)
```

---

### ContainsAll

Memeriksa apakah string mengandung semua nilai.

**Signature:**
```go
func ContainsAll(haystack string, needles []string, ignoreCase bool) bool
```

**Parameters:**
- `haystack`: String sumber
- `needles`: Array substring yang dicari
- `ignoreCase`: Apakah case insensitive

**Returns:**
- `bool`: true jika mengandung semua, false jika tidak

**Example:**
```go
text := "Hello World Test"
result := str.ContainsAll(text, []string{"Hello", "World"}, false)
fmt.Println(result) // Output: true

result2 := str.ContainsAll(text, []string{"Hello", "Test", "Go"}, false)
fmt.Println(result2) // Output: false
```

---

### DoesntContain

Memeriksa apakah string tidak mengandung substring.

**Signature:**
```go
func DoesntContain(haystack string, needles []string, ignoreCase bool) bool
```

**Parameters:**
- `haystack`: String sumber
- `needles`: Array substring yang dicari
- `ignoreCase`: Apakah case insensitive

**Returns:**
- `bool`: true jika tidak mengandung, false jika mengandung

**Example:**
```go
text := "Hello World"
result := str.DoesntContain(text, []string{"Go", "Test"}, false)
fmt.Println(result) // Output: true

result2 := str.DoesntContain(text, []string{"World"}, false)
fmt.Println(result2) // Output: false
```

---

### Deduplicate

Mengganti karakter berurutan dengan karakter tunggal.

**Signature:**
```go
func Deduplicate(s, character string) string
```

**Parameters:**
- `s`: String sumber
- `character`: Karakter yang akan dideduplicate

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello    World"
result := str.Deduplicate(text, " ")
fmt.Println(result) // Output: "Hello World"

text2 := "aabbccdd"
result2 := str.Deduplicate(text2, "a")
fmt.Println(result2) // Output: "abbccdd"
```

---

### EndsWith

Memeriksa apakah string berakhir dengan substring.

**Signature:**
```go
func EndsWith(haystack string, needles []string) bool
```

**Parameters:**
- `haystack`: String sumber
- `needles`: Array substring yang dicari

**Returns:**
- `bool`: true jika berakhir dengan, false jika tidak

**Example:**
```go
text := "Hello World"
result := str.EndsWith(text, []string{"World", "Test"})
fmt.Println(result) // Output: true
```

---

### Finish

Mengakhiri string dengan satu instance nilai.

**Signature:**
```go
func Finish(value, cap string) string
```

**Parameters:**
- `value`: String sumber
- `cap`: String penutup

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello"
result := str.Finish(text, " World")
fmt.Println(result) // Output: "Hello World"

text2 := "Hello World World"
result2 := str.Finish(text2, " World")
fmt.Println(result2) // Output: "Hello World World" (satu instance)
```

---

### Wrap

Membungkus string dengan string yang diberikan.

**Signature:**
```go
func Wrap(value, before string, after ...string) string
```

**Parameters:**
- `value`: String sumber
- `before`: String pembuka
- `after`: String penutup (opsional)

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello"
result := str.Wrap(text, "[", "]")
fmt.Println(result) // Output: "[Hello]"

result2 := str.Wrap(text, "<", ">")
fmt.Println(result2) // Output: "<Hello>"
```

---

### Unwrap

Membongkar string dari string yang diberikan.

**Signature:**
```go
func Unwrap(value, before string, after ...string) string
```

**Parameters:**
- `value`: String sumber
- `before`: String pembuka
- `after`: String penutup (opsional)

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "[Hello World]"
result := str.Unwrap(text, "[", "]")
fmt.Println(result) // Output: "Hello World"

text2 := "<Hello World>"
result2 := str.Unwrap(text2, "<", ">")
fmt.Println(result2) // Output: "Hello World"
```

---

### IsAscii

Memeriksa apakah string adalah ASCII 7-bit.

**Signature:**
```go
func IsAscii(value string) bool
```

**Parameters:**
- `value`: String yang akan dicek

**Returns:**
- `bool`: true jika ASCII, false jika tidak

**Example:**
```go
ascii := "Hello"
nonAscii := "Hello 世界"
fmt.Println(str.IsAscii(ascii))     // Output: true
fmt.Println(str.IsAscii(nonAscii))  // Output: false
```

---

### IsJson

Memeriksa apakah nilai adalah JSON valid.

**Signature:**
```go
func IsJson(value string) bool
```

**Parameters:**
- `value`: String yang akan dicek

**Returns:**
- `bool`: true jika JSON valid, false jika tidak

**Example:**
```go
jsonText := `{"name":"John","age":30}`
notJson := "plain text"
fmt.Println(str.IsJson(jsonText)) // Output: true
fmt.Println(str.IsJson(notJson))  // Output: false
```

---

### IsUrl

Memeriksa apakah nilai adalah URL valid.

**Signature:**
```go
func IsUrl(value string, protocols []string) bool
```

**Parameters:**
- `value`: String yang akan dicek
- `protocols`: Array protocol yang diizinkan (opsional)

**Returns:**
- `bool`: true jika URL valid, false jika tidak

**Example:**
```go
url1 := "https://example.com"
url2 := "ftp://example.com"
url3 := "invalid url"
fmt.Println(str.IsUrl(url1, []string{"http", "https"})) // Output: true
fmt.Println(str.IsUrl(url2, []string{"http", "https"})) // Output: false
fmt.Println(str.IsUrl(url3, nil))                      // Output: false
```

---

### IsUuid

Memeriksa apakah nilai adalah UUID valid.

**Signature:**
```go
func IsUuid(value string) bool
```

**Parameters:**
- `value`: String yang akan dicek

**Returns:**
- `bool`: true jika UUID valid, false jika tidak

**Example:**
```go
uuid := "550e8400-e29b-41d4-a716-446655440000"
notUuid := "not-a-uuid"
fmt.Println(str.IsUuid(uuid))    // Output: true
fmt.Println(str.IsUuid(notUuid)) // Output: false
```

---

### Kebab

Mengkonversi ke kebab case.

**Signature:**
```go
func Kebab(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World Test"
result := str.Kebab(text)
fmt.Println(result) // Output: "hello-world-test"
```

---

### Length

Mengembalikan panjang string (unicode-aware).

**Signature:**
```go
func Length(value string) int
```

**Parameters:**
- `value`: String yang akan dicek

**Returns:**
- `int`: Jumlah karakter

**Example:**
```go
text := "Hello 世界"
fmt.Println(len(text))       // Output: 9 (panjang byte)
fmt.Println(str.Length(text)) // Output: 8 (jumlah karakter)
```

---

### Limit

Membatasi jumlah karakter.

**Signature:**
```go
func Limit(value string, limit int, end string, preserveWords bool) string
```

**Parameters:**
- `value`: String sumber
- `limit`: Batas jumlah karakter
- `end`: String penutup jika terpotong
- `preserveWords`: Apakah mempertahankan kata utuh

**Returns:**
- `string`: String hasil

**Example:**
```go
longText := "This is a very long text that needs truncation"
result := str.Limit(longText, 20, "...", false)
fmt.Println(result) // Output: "This is a very long..."

result2 := str.Limit(longText, 20, "...", true)
fmt.Println(result2) // Output: "This is a very..."
```

---

### Lower

Mengkonversi ke lowercase.

**Signature:**
```go
func Lower(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "HELLO WORLD"
result := str.Lower(text)
fmt.Println(result) // Output: "hello world"
```

---

### Words

Membatasi jumlah kata.

**Signature:**
```go
func Words(value string, words int, end string) string
```

**Parameters:**
- `value`: String sumber
- `words`: Batas jumlah kata
- `end`: String penutup jika terpotong

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "This is a sentence with many words"
result := str.Words(text, 3, "...")
fmt.Println(result) // Output: "This is a..."
```

---

### Numbers

Menghapus semua karakter non-numerik.

**Signature:**
```go
func Numbers(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Phone: 123-456-7890"
result := str.Numbers(text)
fmt.Println(result) // Output: "1234567890"
```

---

### PadBoth

Mempad kedua sisi string.

**Signature:**
```go
func PadBoth(value string, length int, pad string) string
```

**Parameters:**
- `value`: String sumber
- `length`: Panjang target
- `pad`: Karakter padding

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "42"
result := str.PadBoth(text, 5, "0")
fmt.Println(result) // Output: "004200"
```

---

### PadLeft

Mempad sisi kiri string.

**Signature:**
```go
func PadLeft(value string, length int, pad string) string
```

**Parameters:**
- `value`: String sumber
- `length`: Panjang target
- `pad`: Karakter padding

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "42"
result := str.PadLeft(text, 5, "0")
fmt.Println(result) // Output: "00042"
```

---

### PadRight

Mempad sisi kanan string.

**Signature:**
```go
func PadRight(value string, length int, pad string) string
```

**Parameters:**
- `value`: String sumber
- `length`: Panjang target
- `pad`: Karakter padding

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "42"
result := str.PadRight(text, 5, "0")
fmt.Println(result) // Output: "42000"
```

---

### ParseCallback

Menganalisis callback style Class@method.

**Signature:**
```go
func ParseCallback(callback, defaultMethod string) (string, string)
```

**Parameters:**
- `callback`: String callback
- `defaultMethod`: Method default

**Returns:**
- `(string, string)`: Tuple berisi class dan method

**Example:**
```go
callback := "UserController@show"
class, method := str.ParseCallback(callback, "index")
fmt.Println(class, method) // Output: "UserController" "show"

callback2 := "Home"
class2, method2 := str.ParseCallback(callback2, "index")
fmt.Println(class2, method2) // Output: "Home" "index"
```

---

### Position

Mencari posisi pertama substring.

**Signature:**
```go
func Position(haystack, needle string, offset int) int
```

**Parameters:**
- `haystack`: String sumber
- `needle`: String yang dicari
- `offset`: Posisi awal pencarian

**Returns:**
- `int`: Posisi (index), -1 jika tidak ditemukan

**Example:**
```go
text := "Hello World, Go World"
pos := str.Position(text, "World", 0)
fmt.Println(pos) // Output: 6

pos2 := str.Position(text, "World", 10)
fmt.Println(pos2) // Output: 18
```

---

### Random

Menghasilkan string random.

**Signature:**
```go
func Random(length int) string
```

**Parameters:**
- `length`: Panjang string yang diinginkan

**Returns:**
- `string`: String random

**Example:**
```go
result := str.Random(16)
fmt.Println(result) // Output: String random 16 karakter
```

---

### Repeat

Mengulang string.

**Signature:**
```go
func Repeat(s string, times int) string
```

**Parameters:**
- `s`: String sumber
- `times`: Jumlah pengulangan

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Go "
result := str.Repeat(text, 3)
fmt.Println(result) // Output: "Go Go Go "
```

---

### Replace

Mengganti nilai dalam string.

**Signature:**
```go
func Replace(search, replace, subject string, caseSensitive bool) string
```

**Parameters:**
- `search`: String yang dicari
- `replace`: String pengganti
- `subject`: String sumber
- `caseSensitive`: Apakah case sensitive

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World"
result := str.Replace("World", "Go", text, true)
fmt.Println(result) // Output: "Hello Go"

result2 := str.Replace("world", "Go", text, false)
fmt.Println(result2) // Output: "Hello Go" (case insensitive)
```

---

### ReplaceFirst

Mengganti pertama kali muncul.

**Signature:**
```go
func ReplaceFirst(search, replace, subject string) string
```

**Parameters:**
- `search`: String yang dicari
- `replace`: String pengganti
- `subject`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello Hello World"
result := str.ReplaceFirst("Hello", "Hi", text)
fmt.Println(result) // Output: "Hi Hello World"
```

---

### ReplaceStart

Mengganti pertama kali muncul di awal.

**Signature:**
```go
func ReplaceStart(search, replace, subject string) string
```

**Parameters:**
- `search`: String yang dicari
- `replace`: String pengganti
- `subject`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello Hello World"
result := str.ReplaceStart("Hello", "Hi", text)
fmt.Println(result) // Output: "Hi Hello World"

text2 := "World Hello World"
result2 := str.ReplaceStart("Hello", "Hi", text2)
fmt.Println(result2) // Output: "World Hello World" (tidak berubah)
```

---

### ReplaceLast

Mengganti terakhir kali muncul.

**Signature:**
```go
func ReplaceLast(search, replace, subject string) string
```

**Parameters:**
- `search`: String yang dicari
- `replace`: String pengganti
- `subject`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello Hello World"
result := str.ReplaceLast("Hello", "Hi", text)
fmt.Println(result) // Output: "Hello Hi World"
```

---

### ReplaceEnd

Mengganti terakhir kali muncul di akhir.

**Signature:**
```go
func ReplaceEnd(search, replace, subject string) string
```

**Parameters:**
- `search`: String yang dicari
- `replace`: String pengganti
- `subject`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World World"
result := str.ReplaceEnd("World", "Go", text)
fmt.Println(result) // Output: "Hello World Go"

text2 := "Hello Hello World"
result2 := str.ReplaceEnd("Hello", "Hi", text2)
fmt.Println(result2) // Output: "Hello Hello World" (tidak berubah)
```

---

### Remove

Menghapus kemunculan dari string.

**Signature:**
```go
func Remove(search []string, subject string, caseSensitive bool) string
```

**Parameters:**
- `search`: Array string yang akan dihapus
- `subject`: String sumber
- `caseSensitive`: Apakah case sensitive

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World Test"
result := str.Remove([]string{"Hello", "Test"}, text, true)
fmt.Println(result) // Output: " World "

result2 := str.Remove([]string{"hello", "test"}, text, false)
fmt.Println(result2) // Output: " World " (case insensitive)
```

---

### Reverse

Membalik string.

**Signature:**
```go
func Reverse(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello"
result := str.Reverse(text)
fmt.Println(result) // Output: "olleH"
```

---

### Start

Memulai string dengan satu instance nilai.

**Signature:**
```go
func Start(value, prefix string) string
```

**Parameters:**
- `value`: String sumber
- `prefix`: String prefiks

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello"
result := str.Start(text, "Say ")
fmt.Println(result) // Output: "Say Hello"

text2 := "Say Say Hello"
result2 := str.Start(text2, "Say ")
fmt.Println(result2) // Output: "Say Hello"
```

---

### Upper

Mengkonversi ke uppercase.

**Signature:**
```go
func Upper(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "hello world"
result := str.Upper(text)
fmt.Println(result) // Output: "HELLO WORLD"
```

---

### Title

Mengkonversi ke proper case.

**Signature:**
```go
func Title(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "hello world"
result := str.Title(text)
fmt.Println(result) // Output: "Hello World"
```

---

### Snake

Mengkonversi ke snake case.

**Signature:**
```go
func Snake(value, delimiter string) string
```

**Parameters:**
- `value`: String sumber
- `delimiter`: Pemisah

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "HelloWorld"
result := str.Snake(text, "_")
fmt.Println(result) // Output: "hello_world"

text2 := "Hello World Test"
result2 := str.Snake(text2, "_")
fmt.Println(result2) // Output: "hello_world_test"
```

---

### Studly

Mengkonversi ke studly caps case.

**Signature:**
```go
func Studly(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "hello_world"
result := str.Studly(text)
fmt.Println(result) // Output: "HelloWorld"
```

---

### Pascal

Mengkonversi ke Pascal case.

**Signature:**
```go
func Pascal(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "hello_world"
result := str.Pascal(text)
fmt.Println(result) // Output: "HelloWorld"
```

---

### Substr

Mengembalikan bagian string.

**Signature:**
```go
func Substr(s string, start int, length ...int) string
```

**Parameters:**
- `s`: String sumber
- `start`: Posisi awal
- `length`: Panjang (opsional)

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World"
result := str.Substr(text, 0, 5)
fmt.Println(result) // Output: "Hello"

result2 := str.Substr(text, -5, 3)
fmt.Println(result2) // Output: "Wor"
```

---

### SubstrCount

Mengembalikan jumlah kemunculan substring.

**Signature:**
```go
func SubstrCount(haystack, needle string, offset, length int) int
```

**Parameters:**
- `haystack`: String sumber
- `needle`: String yang dicari
- `offset`: Posisi awal (opsional)
- `length`: Panjang (opsional)

**Returns:**
- `int`: Jumlah kemunculan

**Example:**
```go
text := "Hello World, Hello Go"
count := str.SubstrCount(text, "Hello", 0, -1)
fmt.Println(count) // Output: 2

count2 := str.SubstrCount(text, "l", 0, -1)
fmt.Println(count2) // Output: 3
```

---

### Swap

Mengganti keyword dalam string.

**Signature:**
```go
func Swap(m map[string]string, subject string) string
```

**Parameters:**
- `m`: Map keyword dan replacement
- `subject`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "The cat sat on the mat"
mapping := map[string]string{
    "cat": "dog",
    "sat": "sat",
}
result := str.Swap(mapping, text)
fmt.Println(result) // Output: "The dog sat on the mat"
```

---

### Take

Mengambil karakter pertama atau terakhir.

**Signature:**
```go
func Take(s string, limit int) string
```

**Parameters:**
- `s`: String sumber
- `limit`: Jumlah karakter (negatif untuk mengambil dari belakang)

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World"
result := str.Take(text, 5)
fmt.Println(result) // Output: "Hello"

result2 := str.Take(text, -5)
fmt.Println(result2) // Output: "World"
```

---

### ToBase64

Mengkonversi ke Base64 encoding.

**Signature:**
```go
func ToBase64(s string) string
```

**Parameters:**
- `s`: String yang akan dikonversi

**Returns:**
- `string`: String Base64

**Example:**
```go
text := "Hello World"
result := str.ToBase64(text)
fmt.Println(result) // Output: "SGVsbG8gV29ybGQ="
```

---

### FromBase64

Mendekode Base64 string.

**Signature:**
```go
func FromBase64(s string, strict bool) (string, error)
```

**Parameters:**
- `s`: String Base64
- `strict`: Apakah strict mode

**Returns:**
- `(string, error)`: Tuple berisi hasil decode dan error

**Example:**
```go
encoded := "SGVsbG8gV29ybGQ="
result, err := str.FromBase64(encoded, true)
fmt.Println(result, err) // Output: "Hello World" <nil>
```

---

### Lcfirst

Membuat karakter pertama lowercase.

**Signature:**
```go
func Lcfirst(s string) string
```

**Parameters:**
- `s`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "Hello World"
result := str.Lcfirst(text)
fmt.Println(result) // Output: "hello World"
```

---

### Ucfirst

Membuat karakter pertama uppercase.

**Signature:**
```go
func Ucfirst(s string) string
```

**Parameters:**
- `s`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "hello world"
result := str.Ucfirst(text)
fmt.Println(result) // Output: "Hello world"
```

---

### Ucsplit

Memisahkan berdasarkan karakter uppercase.

**Signature:**
```go
func Ucsplit(s string) []string
```

**Parameters:**
- `s`: String sumber

**Returns:**
- `[]string`: Array hasil

**Example:**
```go
text := "HelloWorldTest"
result := str.Ucsplit(text)
fmt.Println(result) // Output: [Hello World Test]
```

---

### WordCount

Mengembalikan jumlah kata.

**Signature:**
```go
func WordCount(s string) int
```

**Parameters:**
- `s`: String sumber

**Returns:**
- `int`: Jumlah kata

**Example:**
```go
text := "Hello World Test"
count := str.WordCount(text)
fmt.Println(count) // Output: 3
```

---

### Trim

Menghapus whitespace dari kedua ujung.

**Signature:**
```go
func Trim(value string, charlist ...string) string
```

**Parameters:**
- `value`: String sumber
- `charlist`: Karakter yang akan dihapus (opsional)

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "  Hello World  "
result := str.Trim(text)
fmt.Println(result) // Output: "Hello World"

result2 := str.Trim(text, "Hd")
fmt.Println(result2) // Output: "ello World"
```

---

### Ltrim

Menghapus whitespace dari awal.

**Signature:**
```go
func Ltrim(value string, charlist ...string) string
```

**Parameters:**
- `value`: String sumber
- `charlist`: Karakter yang akan dihapus (opsional)

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "  Hello World  "
result := str.Ltrim(text)
fmt.Println(result) // Output: "Hello World  "
```

---

### Rtrim

Menghapus whitespace dari akhir.

**Signature:**
```go
func Rtrim(value string, charlist ...string) string
```

**Parameters:**
- `value`: String sumber
- `charlist`: Karakter yang akan dihapus (opsional)

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "  Hello World  "
result := str.Rtrim(text)
fmt.Println(result) // Output: "  Hello World"
```

---

### Squish

Menghapus whitespace ekstra.

**Signature:**
```go
func Squish(value string) string
```

**Parameters:**
- `value`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "  Hello    World  "
result := str.Squish(text)
fmt.Println(result) // Output: "Hello World"
```

---

### StartsWith

Memeriksa apakah string dimulai dengan substring.

**Signature:**
```go
func StartsWith(haystack string, needles []string) bool
```

**Parameters:**
- `haystack`: String sumber
- `needles`: Array substring yang dicari

**Returns:**
- `bool`: true jika dimulai dengan, false jika tidak

**Example:**
```go
text := "Hello World"
result := str.StartsWith(text, []string{"Hello", "Hi"})
fmt.Println(result) // Output: true
```

---

### Match

Mengambil string yang cocok dengan pattern.

**Signature:**
```go
func Match(pattern, subject string) string
```

**Parameters:**
- `pattern`: Regex pattern
- `subject`: String sumber

**Returns:**
- `string`: String yang cocok

**Example:**
```go
text := "Price: $123.45"
result := str.Match(`\$\d+\.\d+`, text)
fmt.Println(result) // Output: "$123.45"

result2 := str.Match(`(\w+)`, text)
fmt.Println(result2) // Output: "Price"
```

---

### IsMatch

Memeriksa apakah string cocok dengan pattern.

**Signature:**
```go
func IsMatch(pattern, value string) bool
```

**Parameters:**
- `pattern`: Regex pattern
- `value`: String yang akan dicek

**Returns:**
- `bool`: true jika cocok, false jika tidak

**Example:**
```go
text := "12345"
result := str.IsMatch(`^\d+$`, text)
fmt.Println(result) // Output: true
```

---

### MatchAll

Mengambil semua string yang cocok dengan pattern.

**Signature:**
```go
func MatchAll(pattern, subject string) ([]string, error)
```

**Parameters:**
- `pattern`: Regex pattern
- `subject`: String sumber

**Returns:**
- `([]string, error)`: Tuple berisi array hasil dan error

**Example:**
```go
text := "abc123def456ghi"
result, err := str.MatchAll(`\d+`, text)
fmt.Println(result, err) // Output: [123 456] <nil>
```

---

### ReplaceArray

Mengganti secara berurutan dengan array.

**Signature:**
```go
func ReplaceArray(search string, replace []string, subject string) string
```

**Parameters:**
- `search`: String yang dicari
- `replace`: Array replacement
- `subject`: String sumber

**Returns:**
- `string`: String hasil

**Example:**
```go
text := "one-two-three-four"
result := str.ReplaceArray("-", []string{"1", "2", "3"}, text)
fmt.Println(result) // Output: "1-2-3-four"
```

---

### ReplaceMatches

Mengganti menggunakan regex pattern.

**Signature:**
```go
func ReplaceMatches(pattern string, replace interface{}, subject string, limit int) (string, error)
```

**Parameters:**
- `pattern`: Regex pattern
- `replace`: String atau fungsi replacement
- `subject`: String sumber
- `limit`: Batas jumlah penggantian (0 untuk unlimited)

**Returns:**
- `(string, error)`: Tuple berisi hasil dan error

**Example:**
```go
text := "Hello123World456"
result, err := str.ReplaceMatches(`\d+`, "X", text, 0)
fmt.Println(result, err) // Output: "HelloXWorldX" <nil>

// Dengan limit
result2, err2 := str.ReplaceMatches(`\d+`, "X", text, 1)
fmt.Println(result2, err2) // Output: "HelloXWorld456" <nil>
```

---

### Slug

Menghasilkan slug yang friendly untuk URL.

**Signature:**
```go
func Slug(title, separator, language string, dictionary map[string]string) string
```

**Parameters:**
- `title`: String sumber
- `separator`: Pemisah
- `language`: Bahasa
- `dictionary`: Dictionary kustom

**Returns:**
- `string`: Slug hasil

**Example:**
```go
title := "Hello World! @#$%^&*() Test"
result := str.Slug(title, "-", "en", nil)
fmt.Println(result) // Output: "hello-world-test"

customDict := map[string]string{
    "&": "and",
}
result2 := str.Slug(title, "-", "en", customDict)
fmt.Println(result2) // Output: "hello-world-and-test"
```

---

### FlushCache

Menghapus semua cache casing.

**Signature:**
```go
func FlushCache()
```

**Parameters:**
- Tidak ada parameter

**Returns:**
- `void`: Tidak ada nilai retorno

**Example:**
```go
str.FlushCache() // Menghapus cache internal
```

---

## Number Helper Functions

### Format

Memformat angka sesuai dengan locale yang ditentukan.

**Signature:**
```go
func Format(number float64, precision *int, maxPrecision *int, locale *string) string
```

**Parameters:**
- `number`: Angka yang akan diformat
- `precision`: Presisi desimal (opsional, bisa nil)
- `maxPrecision`: Presisi maksimal (opsional, bisa nil)
- `locale`: Locale untuk format (opsional, bisa nil, default: "en")

**Returns:**
- `string`: String yang sudah diformat

**Example:**
```go
// Format dasar
formatted := number.Format(1234.567, nil, nil, nil)
// Output: "1234.567"

// Format dengan precision
prec := 2
formatted := number.Format(1234.567, &prec, nil, nil)
// Output: "1234.57"

// Format dengan locale Indonesia
locale := "id"
formatted := number.Format(1234.567, &prec, nil, &locale)
// Output: "1234,57"
```

---

### Currency

Memformat angka sebagai mata uang.

**Signature:**
```go
func Currency(number float64, in string, locale *string, precision *int) string
```

**Parameters:**
- `number`: Angka yang akan diformat
- `in`: Kode mata uang (contoh: "USD", "IDR", "EUR")
- `locale`: Locale untuk format (opsional)
- `precision`: Presisi desimal (opsional, default: 2)

**Returns:**
- `string`: String yang sudah diformat sebagai mata uang

**Example:**
```go
// Format USD
currency := number.Currency(1234.56, "USD", nil, nil)
// Output: "$1234.56"

// Format IDR
currencyIDR := number.Currency(1234567, "IDR", nil, nil)
// Output: "Rp 1234567,00"

// Format EUR
currencyEUR := number.Currency(1234.56, "EUR", nil, nil)
// Output: "€1234.56"
```

**Supported Currencies:**
- USD ($)
- EUR (€)
- GBP (£)
- JPY (¥)
- IDR (Rp)
- INR (₹)
- CNY (¥)
- AUD (A$)
- CAD (C$)

---

### Percentage

Mengkonversi angka menjadi format persentase.

**Signature:**
```go
func Percentage(number float64, precision int, maxPrecision *int, locale *string) string
```

**Parameters:**
- `number`: Angka yang akan dikonversi (misalnya 75.5 untuk 75.5%)
- `precision`: Presisi desimal
- `maxPrecision`: Presisi maksimal (opsional)
- `locale`: Locale untuk format (opsional)

**Returns:**
- `string`: String yang sudah diformat sebagai persentase

**Example:**
```go
percentage := number.Percentage(75.5, 1, nil, nil)
// Output: "0.755%"

percentage := number.Percentage(100, 0, nil, nil)
// Output: "1%"
```

---

### FileSize

Mengkonversi angka menjadi ukuran file.

**Signature:**
```go
func FileSize(bytes float64, precision int, maxPrecision *int) string
```

**Parameters:**
- `bytes`: Jumlah byte
- `precision`: Presisi desimal
- `maxPrecision`: Presisi maksimal (opsional)

**Returns:**
- `string`: String yang sudah diformat sebagai ukuran file

**Example:**
```go
fileSize := number.FileSize(1024*1024*5, 2, nil)
// Output: "5.00 MB"

fileSize2 := number.FileSize(1024*1024*1024*2, 1, nil)
// Output: "2.0 GB"
```

---

### ForHumans

Mengkonversi angka menjadi format yang mudah dibaca manusia.

**Signature:**
```go
func ForHumans(number float64, precision int, maxPrecision *int, abbreviate bool) string
```

**Parameters:**
- `number`: Angka yang akan dikonversi
- `precision`: Presisi desimal
- `maxPrecision`: Presisi maksimal (opsional)
- `abbreviate`: Apakah menggunakan singkatan (true) atau nama penuh (false)

**Returns:**
- `string`: String yang mudah dibaca manusia

**Example:**
```go
human := number.ForHumans(1500000, 1, nil, true)
// Output: "1.5M"

humanFull := number.ForHumans(1500000, 1, nil, false)
// Output: "1.5 million"
```

---

### Abbreviate

Mengkonversi ke bentuk singkatan.

**Signature:**
```go
func Abbreviate(number float64, precision int, maxPrecision *int) string
```

**Parameters:**
- `number`: Angka yang akan disingkat
- `precision`: Presisi desimal
- `maxPrecision`: Presisi maksimal (opsional)

**Returns:**
- `string`: String singkatan

**Example:**
```go
abbreviated := number.Abbreviate(1500000, 1, nil)
// Output: "1.5M"
```

---

### Ordinal

Mengkonversi angka ke bentuk ordinal (1st, 2nd, 3rd, etc.).

**Signature:**
```go
func Ordinal(number float64, locale *string) string
```

**Parameters:**
- `number`: Angka yang akan dikonversi
- `locale`: Locale untuk format (opsional)

**Returns:**
- `string`: String ordinal

**Example:**
```go
for i := 1; i <= 5; i++ {
    ordinal := number.Ordinal(float64(i), nil)
    fmt.Printf("%d -> %s\n", i, ordinal)
}
// Output:
// 1 -> 1st
// 2 -> 2nd
// 3 -> 3rd
// 4 -> 4th
// 5 -> 5th
```

---

### Clamp

Membatasi angka antara nilai minimum dan maksimum.

**Signature:**
```go
func Clamp(number, min, max float64) float64
```

**Parameters:**
- `number`: Angka yang akan dibatasi
- `min`: Nilai minimum
- `max`: Nilai maksimum

**Returns:**
- `float64`: Angka yang sudah dibatasi

**Example:**
```go
clamped := number.Clamp(150, 0, 100)
// Output: 100

clamped2 := number.Clamp(-10, 0, 100)
// Output: 0

clamped3 := number.Clamp(50, 0, 100)
// Output: 50
```

---

### Summarize

Mengkonversi dengan unit kustom.

**Signature:**
```go
func Summarize(number float64, precision int, maxPrecision *int, units map[int]string) string
```

**Parameters:**
- `number`: Angka yang akan disimpulkan
- `precision`: Presisi desimal
- `maxPrecision`: Presisi maksimal (opsional)
- `units`: Map unit kustom

**Returns:**
- `string`: String hasil

**Example:**
```go
customUnits := map[int]string{
    3: "K",
    6: "M",
    9: "B",
}
summarized := number.Summarize(1500000, 1, nil, customUnits)
// Output: "1.5M"
```

---

### Pairs

Membagi angka menjadi pasangan nilai min/max.

**Signature:**
```go
func Pairs(to, by, offset float64) [][]float64
```

**Parameters:**
- `to`: Nilai target
- `by`: Interval
- `offset`: Offset awal

**Returns:**
- `[][]float64`: Array pasangan

**Example:**
```go
pairs := number.Pairs(100, 25, 0)
// Output: [[0 25] [25 50] [50 75] [75 100]]

pairs2 := number.Pairs(100, 30, 5)
// Output: [[5 35] [35 65] [65 95] [95 100]]
```

---

### Trim

Menghapus angka nol di belakang desimal.

**Signature:**
```go
func Trim(number float64) float64
```

**Parameters:**
- `number`: Angka yang akan dibersihkan

**Returns:**
- `float64`: Angka hasil

**Example:**
```go
trimmed := number.Trim(123.45000)
// Output: 123.45

trimmed2 := number.Trim(100.000)
// Output: 100
```

---

### WithLocale

Menjalankan callback dengan locale tertentu.

**Signature:**
```go
func WithLocale(locale string, callback func())
```

**Parameters:**
- `locale`: Locale yang akan digunakan
- `callback`: Fungsi yang akan dijalankan

**Returns:**
- `void`: Tidak ada nilai retorno

**Example:**
```go
precision := 2
number.WithLocale("id", func() {
    formatted := number.Format(1234.56, &precision, nil, nil)
    fmt.Println(formatted) // Output: "1.234,56"
})
```

---

### UseLocale

Mengatur locale default.

**Signature:**
```go
func UseLocale(locale string)
```

**Parameters:**
- `locale`: Locale yang akan dijadikan default

**Returns:**
- `void`: Tidak ada nilai retorno

**Example:**
```go
number.UseLocale("id")
fmt.Println(number.DefaultLocale()) // Output: "id"

formatted := number.Format(1234.56, nil, nil, nil)
// Output: "1.234,56"
```

---

### DefaultLocale

Mengembalikan locale default.

**Signature:**
```go
func DefaultLocale() string
```

**Parameters:**
- Tidak ada parameter

**Returns:**
- `string`: Locale default saat ini

**Example:**
```go
number.UseLocale("en")
locale := number.DefaultLocale()
fmt.Println(locale) // Output: "en"
```

---

### DefaultCurrency

Mengembalikan mata uang default.

**Signature:**
```go
func DefaultCurrency() string
```

**Parameters:**
- Tidak ada parameter

**Returns:**
- `string`: Mata uang default saat ini

**Example:**
```go
number.UseCurrency("GBP")
currency := number.DefaultCurrency()
fmt.Println(currency) // Output: "GBP"
```