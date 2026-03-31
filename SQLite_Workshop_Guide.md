# Workshop Session 2: Adding SQLite Database to Expense Tracker
## WorldSkills Mobile Application Development

---

## 📋 Session Overview

**Prerequisites:** Completed Session 1 (Basic Expense Tracker UI)  
**Learning Outcomes:**
- Understand what databases are and why we need them
- Learn the basics of SQLite in Android
- Implement persistent data storage
- Perform CRUD operations (Create, Read, Update, Delete)

---

## 🎯 What We'll Build

We'll transform our expense tracker from using temporary in-memory storage to using a real SQLite database. This means:
- ✅ Expenses will persist even after closing the app
- ✅ Data survives app restarts
- ✅ Professional data management practices

---

## 📚 Part 1: Understanding the Problem

### The Current Issue

In Session 1, our expenses were stored like this:

```kotlin
val expenseItems = remember {
    mutableStateListOf(
        Expense("Test 1", 12.50, Category.SHOPPING),
        // ... more expenses
    )
}
```

**Problem:** When you close the app, all data is lost! 🚫

### Why? Memory vs. Storage

- **Memory (RAM):** Fast but temporary - like writing on a whiteboard
- **Storage (Database):** Slower but permanent - like writing in a notebook

Our current app uses memory. We need to use storage!

---

## 📚 Part 2: What is SQLite?

### SQLite Basics

**SQLite** is a lightweight database that:
- Stores data in a file on your device
- Organizes data in **tables** (like Excel spreadsheets)
- Uses **SQL** (Structured Query Language) to manage data

### Our Database Structure

Imagine a table like this:

```
Expenses Table
┌────┬─────────────┬────────┬──────────┐
│ id │ description │ amount │ category │
├────┼─────────────┼────────┼──────────┤
│ 1  │ Coffee      │ 5.50   │ Food     │
│ 2  │ Bus Ticket  │ 2.00   │ Transport│
│ 3  │ Shoes       │ 89.99  │ Shopping │
└────┴─────────────┴────────┴──────────┘
```

Each row is one expense. Each column is a piece of information.

---

## 🛠️ Part 3: Step-by-Step Implementation

### Step 1: Add SQLite Library

**File:** `libs.versions.toml`

#### What is this file?

`libs.versions.toml` is Android's **dependency catalog**. Think of it as a shopping list for your app:
- It tells Android Studio which external libraries (tools) to download
- It manages version numbers in one place
- It makes it easy to update libraries later

#### What to add:

```toml
[versions]
agp = "8.7.3"  # Existing line
kotlin = "2.1.0"  # Existing line
# ... other existing versions ...
sqlite = "2.4.0"  # ← ADD THIS LINE

[libraries]
androidx-core-ktx = { ... }  # Existing
androidx-lifecycle-runtime-ktx = { ... }  # Existing
# ... other existing libraries ...
androidx-sqlite-ktx = { group = "androidx.sqlite", name = "sqlite-ktx", version.ref = "sqlite" }  # ← ADD THIS LINE
```

#### Why do we need this?

- **`sqlite = "2.4.0"`**: Defines the version number we want to use
- **`androidx-sqlite-ktx`**: This is the actual SQLite library for Android
  - `group`: Who made it (Google's AndroidX team)
  - `name`: What it's called
  - `version.ref`: Points to the version we defined above

#### After adding these lines:

1. A notification will appear in Android Studio
2. Click **"Sync Now"** to download the library
3. Wait for the sync to complete

---

### Step 2: Update Data Model

**File:** `MainActivity.kt`

Find your `Expense` data class and add an `id` field:

#### Before:
```kotlin
data class Expense(
    val description: String,
    val amount: Double,
    val category: Category
)
```

#### After:
```kotlin
data class Expense(
    val id: Int = 0,  // ← ADD THIS: Every database record needs a unique ID
    val description: String,
    val amount: Double,
    val category: Category
)
```

#### Why add `id`?

- **Primary Key:** The `id` uniquely identifies each expense
- **Default value `0`:** When creating a new expense, we don't assign the ID yet - the database will do it automatically
- **Auto-increment:** The database will assign 1, 2, 3, 4, etc.

---

### Step 3: Create Database Helper

**Create new file:** Right-click on `com.example.firstproject` → New → Kotlin Class/File → Name it `ExpenseDbHelper`

```kotlin
package com.example.firstproject

import android.content.Context
import android.database.sqlite.SQLiteDatabase
import android.database.sqlite.SQLiteOpenHelper

class ExpenseDbHelper(context: Context) :
    SQLiteOpenHelper(context, DB_NAME, null, DB_VERSION) {

    companion object {
        const val DB_NAME = "expense_database"
        const val DB_VERSION = 1
        const val TABLE = "expenses"
    }

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("""
            CREATE TABLE $TABLE (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                description TEXT NOT NULL,
                amount REAL NOT NULL,
                category TEXT NOT NULL
            )
        """)
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS $TABLE")
        onCreate(db)
    }
}
```

#### Code Explanation:

**1. Class Declaration:**
```kotlin
class ExpenseDbHelper(context: Context) :
    SQLiteOpenHelper(context, DB_NAME, null, DB_VERSION)
```
- We extend `SQLiteOpenHelper` - Android's built-in database helper
- `context`: Link to the app (needed to access storage)
- `DB_NAME`: Name of our database file
- `DB_VERSION`: Version number (important for upgrades)

**2. Constants:**
```kotlin
companion object {
    const val DB_NAME = "expense_database"  // File name
    const val DB_VERSION = 1                 // Version 1
    const val TABLE = "expenses"             // Table name
}
```

**3. onCreate Method:**
```kotlin
override fun onCreate(db: SQLiteDatabase) {
    db.execSQL("""
        CREATE TABLE $TABLE (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            description TEXT NOT NULL,
            amount REAL NOT NULL,
            category TEXT NOT NULL
        )
    """)
}
```

This runs **only once** when the app first creates the database.

**SQL Breakdown:**
- `CREATE TABLE expenses`: Make a new table
- `id INTEGER PRIMARY KEY AUTOINCREMENT`: 
  - `INTEGER`: Whole number
  - `PRIMARY KEY`: Unique identifier
  - `AUTOINCREMENT`: Database assigns 1, 2, 3, etc.
- `description TEXT NOT NULL`: Text field, cannot be empty
- `amount REAL NOT NULL`: Decimal number, cannot be empty
- `category TEXT NOT NULL`: Text field, cannot be empty

**4. onUpgrade Method:**
```kotlin
override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
    db.execSQL("DROP TABLE IF EXISTS $TABLE")
    onCreate(db)
}
```

Runs when you increase `DB_VERSION`. It:
1. Deletes the old table
2. Creates a new one

⚠️ **Warning:** This deletes all data! In real apps, you'd migrate data instead.

---

### Step 4: Create Data Access Object (DAO)

**Create new file:** `ExpenseDao.kt`

```kotlin
package com.example.firstproject

import android.content.ContentValues

class ExpenseDao(private val dbHelper: ExpenseDbHelper) {

    // INSERT
    fun insert(expense: Expense): Long {
        val db = dbHelper.writableDatabase

        val values = ContentValues().apply {
            put("description", expense.description)
            put("amount", expense.amount)
            put("category", expense.category.label)
        }

        return db.insert(ExpenseDbHelper.TABLE, null, values)
    }

    // GET ALL
    fun getAllExpenses(): List<Expense> {
        val db = dbHelper.readableDatabase
        val cursor = db.rawQuery(
            "SELECT * FROM ${ExpenseDbHelper.TABLE} ORDER BY id DESC",
            null
        )

        val list = mutableListOf<Expense>()

        cursor.use {
            while (it.moveToNext()) {
                val expense = Expense(
                    id = it.getInt(it.getColumnIndexOrThrow("id")),
                    description = it.getString(it.getColumnIndexOrThrow("description")),
                    amount = it.getDouble(it.getColumnIndexOrThrow("amount")),
                    category = Category.entries.find { cat ->
                        cat.label == it.getString(it.getColumnIndexOrThrow("category"))
                    } ?: Category.OTHERS
                )
                list.add(expense)
            }
        }

        return list
    }

    // UPDATE
    fun update(expense: Expense): Int {
        val db = dbHelper.writableDatabase

        val values = ContentValues().apply {
            put("description", expense.description)
            put("amount", expense.amount)
            put("category", expense.category.label)
        }

        return db.update(
            ExpenseDbHelper.TABLE,
            values,
            "id = ?",
            arrayOf(expense.id.toString())
        )
    }

    // DELETE
    fun delete(id: Int): Int {
        val db = dbHelper.writableDatabase

        return db.delete(
            ExpenseDbHelper.TABLE,
            "id = ?",
            arrayOf(id.toString())
        )
    }
}
```

#### What is a DAO?

**DAO** = **D**ata **A**ccess **O**bject

It's a class that handles all database operations. Think of it as a translator between your app and the database.

#### Function Breakdown:

**1. INSERT - Add New Expense**
```kotlin
fun insert(expense: Expense): Long {
    val db = dbHelper.writableDatabase  // Open database for writing
    
    val values = ContentValues().apply {
        put("description", expense.description)  // Map Kotlin values
        put("amount", expense.amount)            // to database columns
        put("category", expense.category.label)
    }
    
    return db.insert(ExpenseDbHelper.TABLE, null, values)  // Returns new row ID
}
```

- `ContentValues`: A container for column-value pairs
- `db.insert()`: Returns the ID of the new row (or -1 if failed)

**2. GET ALL - Retrieve All Expenses**
```kotlin
fun getAllExpenses(): List<Expense> {
    val db = dbHelper.readableDatabase  // Open for reading
    
    // Execute SQL query
    val cursor = db.rawQuery(
        "SELECT * FROM ${ExpenseDbHelper.TABLE} ORDER BY id DESC",
        null
    )
    
    val list = mutableListOf<Expense>()
    
    cursor.use {  // Automatically closes cursor when done
        while (it.moveToNext()) {  // Loop through each row
            val expense = Expense(
                id = it.getInt(it.getColumnIndexOrThrow("id")),
                description = it.getString(it.getColumnIndexOrThrow("description")),
                amount = it.getDouble(it.getColumnIndexOrThrow("amount")),
                category = Category.entries.find { cat ->
                    cat.label == it.getString(it.getColumnIndexOrThrow("category"))
                } ?: Category.OTHERS
            )
            list.add(expense)
        }
    }
    
    return list
}
```

- **Cursor:** Think of it as a pointer that moves through database rows
- `moveToNext()`: Move to the next row (returns false when no more rows)
- `getInt()`, `getString()`, `getDouble()`: Extract data from columns
- `getColumnIndexOrThrow()`: Find which column number "id" is in
- `ORDER BY id DESC`: Show newest expenses first

**3. UPDATE - Modify Existing Expense**
```kotlin
fun update(expense: Expense): Int {
    val db = dbHelper.writableDatabase
    
    val values = ContentValues().apply {
        put("description", expense.description)
        put("amount", expense.amount)
        put("category", expense.category.label)
    }
    
    return db.update(
        ExpenseDbHelper.TABLE,
        values,
        "id = ?",                          // WHERE clause
        arrayOf(expense.id.toString())     // Replace ? with this value
    )
}
```

- `"id = ?"`: SQL WHERE clause (find row where id matches)
- `arrayOf(expense.id.toString())`: The value to replace `?`
- Returns: Number of rows updated (should be 1)

**4. DELETE - Remove Expense**
```kotlin
fun delete(id: Int): Int {
    val db = dbHelper.writableDatabase
    
    return db.delete(
        ExpenseDbHelper.TABLE,
        "id = ?",
        arrayOf(id.toString())
    )
}
```

- Similar to update, but deletes the row
- Returns: Number of rows deleted (should be 1)

---

### Step 5: Update MainActivity

Now we need to change `BodyContent` to use the database instead of a list.

#### Find this section in `BodyContent`:

**Before:**
```kotlin
@Composable
fun BodyContent(
    snackbarHostState: SnackbarHostState,
    scope: CoroutineScope,
    modifier: Modifier
) {
    val expenseItems = remember {
        mutableStateListOf(
            Expense("Test 1", 12.50, Category.SHOPPING),
            Expense("Test 2", 12.40, Category.FOOD),
            Expense("Test 3", 1.50, Category.TRANSPORT),
            Expense("Test 3", 1.50, Category.OTHERS)
        )
    }

    val totalExpense = expenseItems.sumOf { it.amount }
    var expenseToEdit by remember { mutableStateOf<Expense?>(null) }
    
    // ... rest of the code
}
```

#### After:

**Add these imports at the top of the file:**
```kotlin
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.ui.platform.LocalContext
```

**Replace BodyContent:**
```kotlin
@Composable
fun BodyContent(
    snackbarHostState: SnackbarHostState,
    scope: CoroutineScope,
    modifier: Modifier
) {
    val context = LocalContext.current  // Get app context

    // Create database helper and DAO
    val dao = remember {
        ExpenseDao(ExpenseDbHelper(context))
    }

    // State to hold expenses (now from database)
    var expenseItems by remember { mutableStateOf(listOf<Expense>()) }

    // Function to reload expenses from database
    fun loadExpenses() {
        expenseItems = dao.getAllExpenses()
    }

    // Load expenses when screen first appears
    LaunchedEffect(Unit) {
        loadExpenses()
    }

    val totalExpense = expenseItems.sumOf { it.amount }
    var expenseToEdit by remember { mutableStateOf<Expense?>(null) }

    Column(modifier = modifier.padding(horizontal = 16.dp).verticalScroll(rememberScrollState())){
        Spacer(modifier = Modifier.size(8.dp))
        SummaryCard(totalExpense = totalExpense, expenseCount = expenseItems.size)
        Spacer(modifier = Modifier.size(8.dp))
        Text(
            text = "Expenses",
            fontWeight = FontWeight.Bold,
            fontSize = 16.sp
        )
        Spacer(modifier = Modifier.size(8.dp))
        ExpensesList(
            expenseItems = expenseItems,
            onDelete = {
                dao.delete(it.id)  // ← Delete from database
                loadExpenses()     // ← Reload to refresh UI
            },
            onEdit = { expenseToEdit = it }
        )
        Spacer(modifier = Modifier.size(8.dp))
        Text(
            text = if (expenseToEdit == null) "Add New Expense" else "Edit Expense",
            fontWeight = FontWeight.Bold,
            fontSize = 16.sp
        )
        Spacer(modifier = Modifier.size(8.dp))
        AddExpenseForm(
            onAdd = {
                dao.insert(it)   // ← Insert into database
                loadExpenses()   // ← Reload to refresh UI
            },
            onEdit = { old, new ->
                dao.update(new.copy(id = old.id))  // ← Update in database
                loadExpenses()                      // ← Reload to refresh UI
                expenseToEdit = null
            },
            expenseToEdit = expenseToEdit
        )
    }
}
```

#### Code Explanation:

**1. Get Context:**
```kotlin
val context = LocalContext.current
```
- Context is a reference to the app
- Needed to access device storage (where database lives)

**2. Create DAO:**
```kotlin
val dao = remember {
    ExpenseDao(ExpenseDbHelper(context))
}
```
- `remember`: Create once and reuse (don't recreate every time UI redraws)
- Creates the database helper and DAO

**3. State for Expenses:**
```kotlin
var expenseItems by remember { mutableStateOf(listOf<Expense>()) }
```
- Changed from `mutableStateListOf` to `mutableStateOf(listOf<Expense>())`
- Starts as empty list
- Will be filled from database

**4. Load Function:**
```kotlin
fun loadExpenses() {
    expenseItems = dao.getAllExpenses()
}
```
- Simple helper function
- Fetches all expenses from database
- Updates the state (which triggers UI refresh)

**5. Initial Load:**
```kotlin
LaunchedEffect(Unit) {
    loadExpenses()
}
```
- `LaunchedEffect`: Runs once when the composable appears
- Loads expenses from database on app start

**6. Updated Operations:**

**Delete:**
```kotlin
onDelete = {
    dao.delete(it.id)  // Remove from database
    loadExpenses()     // Refresh UI
}
```

**Add:**
```kotlin
onAdd = {
    dao.insert(it)   // Add to database
    loadExpenses()   // Refresh UI
}
```

**Edit:**
```kotlin
onEdit = { old, new ->
    dao.update(new.copy(id = old.id))  // Keep same ID, update other fields
    loadExpenses()                      // Refresh UI
    expenseToEdit = null
}
```

---

### Step 6: Fix AddExpenseForm

One small change in `AddExpenseForm`:

**Find this line:**
```kotlin
val newExpense = Expense(description, amount.toDouble(), categoryEnum)
```

**Change to:**
```kotlin
val newExpense = Expense(
    description = description, 
    amount = amount.toDouble(), 
    category = categoryEnum
)
```

#### Why?

Because we added `id` as the first parameter, we need to use **named parameters** to skip it. The database will assign the ID automatically.

---

## 🎯 Part 4: Testing Your App

### Test Steps:

1. **Run the app**
2. **Add some expenses**
3. **Close the app completely** (swipe it away from recent apps)
4. **Reopen the app**
5. **Check:** Your expenses should still be there! 🎉

### What to Test:

✅ **Add:** Create new expenses  
✅ **Read:** See all expenses  
✅ **Update:** Edit an expense  
✅ **Delete:** Remove an expense  
✅ **Persistence:** Close and reopen - data survives!

---

## 📝 Summary: Before vs After

### Before (In-Memory):
```
Add Expense → Store in List → UI Updates
Close App → Data Lost 🚫
```

### After (Database):
```
Add Expense → Save to Database → UI Updates
Close App → Data Persists ✅
Reopen App → Load from Database → UI Shows Data
```

---

## 🎓 Key Concepts Learned

1. **SQLite Database:** Permanent storage for app data
2. **Database Helper:** Creates and manages database structure
3. **DAO Pattern:** Separates database logic from UI
4. **CRUD Operations:** Create, Read, Update, Delete
5. **Primary Keys:** Unique identifiers for records
6. **Data Persistence:** Data survives app restarts

---

## 🏆 Challenges: Try it Yourself

1. Add a "Clear All" button to delete all expenses
2. Add a search function to filter expenses by description

---

## 📚 Additional Resources

- [Android SQLite Guide](https://developer.android.com/training/data-storage/sqlite)
- [SQL Tutorial](https://www.w3schools.com/sql/)
- [Kotlin Official Docs](https://kotlinlang.org/docs/home.html)
