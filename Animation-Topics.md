## UIKit Animations
### Centering animation  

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

## Centering delay animation  
<img width="200" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/delayAnimation.gif">  

```swift
        let animator2 = UIViewPropertyAnimator(duration: 2.0, curve: .easeOut, animations: {
            self.animationViewCenteringAnchor?.constant = self.centeringEdgeOnScreen
            self.view.layoutIfNeeded()

        })
        animator2.startAnimation(afterDelay: 1)

```


## Core Animations  
### CA shake animation  
<img width="200" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/CAShake.gif"> 

```swift
 let animation = CAKeyframeAnimation()
        animation.keyPath = "position.x"
        animation.values = [0, 10, -10, 10, 0]
        animation.keyTimes = [0, 0.16, 0.5, 0.83, 1]
        animation.duration = 0.4

        animation.isAdditive = true
        signInButton.layer.add(animation, forKey: "shake")
```