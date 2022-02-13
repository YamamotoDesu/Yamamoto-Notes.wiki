## 1. Create a Target

![UT1](https://user-images.githubusercontent.com/47273077/153738954-616c0d01-7b76-44fe-9f22-a9fa06ad5603.jpeg)

![UT2](https://user-images.githubusercontent.com/47273077/153739040-05c2ed16-350d-463e-8903-9c88e5da0799.jpeg)

## 2. Add a Unit Test  
![UT3](https://user-images.githubusercontent.com/47273077/153739413-b926f29b-2f31-4dea-b9de-021abebecb8c.jpeg)

![Ut4](https://user-images.githubusercontent.com/47273077/153739421-5054a448-3587-4f16-ac2d-ae6a47bfa9d5.jpeg)

## 3. Example of UT
```swift
import Foundation
import XCTest

@testable import Bankey

class Test: XCTestCase {
    var formatter: CurrencyFormatter!
    
    override func setUp() {
        super.setUp()
        formatter = CurrencyFormatter()

    }
    
    func testShouldBeVisible() throws {
        let result = formatter.breakIntoDollarsAndCents(929466.23)
        XCTAssertEqual(result.0, "929,466")
        XCTAssertEqual(result.1, "23")
    }
    
    func testDollarsFormatted() throws {
        let result = formatter.dollarsFormatted(929466.23)
        XCTAssertEqual(result, "$929,466.23")
    }
    
    func testZeroDollersFormatted() throws {
        let result = formatter.dollarsFormatted(0)
        XCTAssertEqual(result, "$0.00")
    }
}
```

* UT Snippets
```swift
import Foundation
import XCTest

@testable import Bankey

class Test: XCTestCase {
    var vc: ViewController
    
    override func setUp() {
        super.setUp()
        vc = ViewController()
        vc.loadViewIfNeeded()
    }
    
    func testShouldBeVisible() throws {
        let isViewLoaded = vc.isViewLoaded
        XCTAssertTrue(isViewLoaded)
    }
}

```

