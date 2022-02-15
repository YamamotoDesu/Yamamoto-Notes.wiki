## UIKit Animations
### animation1
<img width="auto" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/animation1.gif">

```swift
    //animation
    var leadingEdgeOnScreen: CGFloat = 150
    var leadingEdgeOffScreen: CGFloat = -1000
    
    var titleLeadingAnchor: NSLayoutConstraint?

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        animate()
    }

    private func layout() {
        view.addSubview(applicationLabel)
        titleLeadingAnchor = applicationLabel.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: leadingEdgeOffScreen)
        titleLeadingAnchor?.isActive = true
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