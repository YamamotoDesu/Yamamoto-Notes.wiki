## List Basic

### 1. Remove a List Data(layout.simple_list_item_1)
activity_main.xml
```xml
    <ListView
        android:id="@+id/list"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />
```

MainActivity.kt
```kt

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val data = mutableListOf("胡椒", "ターメリック", "コリアンダー", "生姜", "ニンニク", "サフラン")

         var adapter = ArrayAdapter(
            this,
            android.R.layout.simple_list_item_1,
            data
        )

        val list = findViewById<ListView>(R.id.list)
        list.adapter = adapter

        list.setOnItemClickListener { av, view, position, id ->
            adapter.remove((view as TextView).text as String)
        }
    }

```

<img width="475" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/removeListData.gif">


## 2. `choiceMode="multipleChoice"`(simple_list_item_multiple_choice)

activity_main.xml
```xml
    <ListView
        android:id="@+id/list"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:choiceMode="multipleChoice"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />
```

MainActivity.kt
```kt

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val data = arrayOf("胡椒", "ターメリック", "コリアンダー", "生姜", "ニンニク", "サフラン")

                var adapter = ArrayAdapter(
            this,
            android.R.layout.simple_list_item_multiple_choice,
            data
        )


        val list = findViewById<ListView>(R.id.list)
        list.adapter = adapter

     }
}

```

<img width="475" src="https://user-images.githubusercontent.com/47273077/159201547-6f101b93-978d-49ed-8484-f9a110ed153f.png">

