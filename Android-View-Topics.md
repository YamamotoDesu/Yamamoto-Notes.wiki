## 1. Set a Fragment to the other fragment inside the LinearLayout

```kotlin
class TitleFragment : Fragment() {

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {

        val binding: FragmentTitleBinding
            = DataBindingUtil.inflate(
            inflater,
            R.layout.fragment_title,
            container,false
        )
        return binding.root
    }
}
```


```xml
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:orientation="vertical">
                <fragment
                    android:id="@+id/titleFragment"
                    android:name="com.example.android.navigation.TitleFragment"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent" />
        </LinearLayout>

</layout>

```

## [What does LayoutInflator do?](https://stackoverflow.com/questions/3477422/what-does-layoutinflater-in-android-do)
