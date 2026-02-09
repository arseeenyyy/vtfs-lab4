# ПЛР №4: Файловая система vtfs
## Архитектура
### Структура ядра 
- super_block - управление суперблоком файловой системы
- inode - метаданные файла
- dentry - связь имен файлов с inode в каталогах

### Хранилище в памяти
Все файлы хранятся в глобальном связном списке структур vtfs_file_info: 
```c
struct vtfs_file_info {
    char name[256];             // имя файла
    ino_t ino;                  // номер inode
    ino_t parent_ino;           // родительский inode
    bool is_dir;                // является ли директорией
    struct vtfs_file_content {  // содержимое файла
        char *data;            // данные
        size_t size;           // текущий размер
        size_t allocated;      // выделенная память
    } content;
    struct mutex lock;         // мьютекс для синхронизации
    struct list_head list;     // элемент в списке файлов
};
```

### Операции файловой системы
| Структура | Операции | Назначение |
|-----------|----------|------------|
| `inode_operations` | `lookup`, `create`, `unlink`, `mkdir`, `rmdir`, `link` | Управление метаданными и структурой файловой системы |
| `file_operations` | `read`, `write`, `iterate_shared` | Работа с содержимым файлов и директорий |

#### Запуск 
```
python3 server.py
```
#### Сборка и загрузка модуля ядра 
```
make
sudo insmod vtfs.ko
```
#### Монтирование файловой системы 
```
sudo mkdir -p /mnt/vt
sudo mount -t vtfs none /mnt/vt -o token=vtffs
```

#### Примеры операций
```
# Создание и запись файла
echo "Hello World" > /mnt/vt/test.txt

# Чтение файла
cat /mnt/vt/test.txt

# Создание директории
mkdir /mnt/vt/dir1

# Просмотр содержимого
ls -la /mnt/vt/

# Создание жесткой ссылки
ln /mnt/vt/test.txt /mnt/vt/link.txt

# Удаление файла
rm /mnt/vt/test.txt

# Удаление директории
rmdir /mnt/vt/dir1
```
