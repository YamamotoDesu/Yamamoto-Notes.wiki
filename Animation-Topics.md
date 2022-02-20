## UIKit Animations
### animation1
<img width="200" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/animation1.gif">

```swift
    let applicationLabel = UILabel()

    //animation
    var centeringEdgeOnScreen: CGFloat = 0
    var centeringEdgeOffScreen: CGFloat = -1000
    
    var titleCenteringAnchor: NSLayoutConstraint?

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        animate()
    }

    private func layout() {
        view.addSubview(applicationLabel)
        titleCenteringAnchor = applicationLabel.centerXAnchor.constraint(equalTo: view.centerXAnchor, constant: centeringEdgeOffScreen)
        titleCenteringAnchor?.isActive = true
    }

    private func animate() {
        let animator1 = UIViewPropertyAnimator(duration: 0.25, curve: .easeOut, animations: {
            self.titleLeadingAnchor?.constant = self.leadingEdgeOnScreen
            self.view.layoutIfNeeded()
        })
        animator1.startAnimation()
    }
```


## Core Animations