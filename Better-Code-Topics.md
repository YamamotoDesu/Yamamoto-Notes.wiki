## 可能ならIdentifieableを使う
### As it is
```swift
struct User: Decodable {
    let id: Int
    // ...
}

struct UserDataSource {
    // 引数はIntであればなんでも受け入れるように見えてしまう。
    func loadUser(for id: Int) -> User {
        // 本来はDBなどから取得したものを返すなど
        // ...
    }
}

let user = UserDataSource().loadUser(for: 1)
```

### To be
```swift
struct User: Decodable, Identifiable {
    let id: Int
}

struct UserDataSource {
    func loadUser(for id: User.ID) -> User {
        // DBなどから取得したものを返すなど
        // ...
    }
}

```