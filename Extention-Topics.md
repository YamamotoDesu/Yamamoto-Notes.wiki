## UITextField
### 1.Password Secure 
<img width="588" src="https://user-images.githubusercontent.com/47273077/154050623-50cc3fa3-9652-49c7-9ed4-e56868b04982.png">

#### Extention:  

```swift  
import Foundation
import UIKit

let passwordToggleButton = UIButton(type: .custom)

extension UITextField {
    
    func enablePasswordToggle(){
        passwordToggleButton.setImage(UIImage(systemName: "eye.fill"), for: .normal)
        passwordToggleButton.setImage(UIImage(systemName: "eye.slash.fill"), for: .selected)
        passwordToggleButton.addTarget(self, action: #selector(togglePasswordView), for: .touchUpInside)
        rightView = passwordToggleButton
        rightViewMode = .always
    }
    
    @objc func togglePasswordView(_ sender: Any) {
        isSecureTextEntry.toggle()
        passwordToggleButton.isSelected.toggle()
    }
}
```   

#### How to use:  
```swift
passwordTextField.enablePasswordToggle()
```


***
