## [ScrollableView vs UICollectionView vs UITableView](https://github.com/jrasmusson/ios-professional-course/tree/main/Bankey/5-Scrollable-ViewControllers)
* ScrollableView(Common)
  *  Pros
     - Makes anything scrollable
     - Minimalist
     - Full controll
     - Good for long pages
  *  Cons
     - Can't easily reload
     - No built in affordances   
      (i.e. pull to reload)
     - Full controll
     - Auto Layout more complext
     
* UICollectionView(Rare)
  *  Pros
     - Customizable layouts
     - Multi-column scrollable
     - Can dynamically change layout
     - Good for photos in a grid
  *  Cons
     - More complex
     - Often overkill

* UITableView(All the time)
  *  Pros
     - Heighly performant
     (reuseIdentifiers)
     - Many affordances built in
      (header, footer, sections)
     - Perfext for single column lists
  *  Cons
     - Hard to do complext non-single column layouts

## How to resolve StackView Complains
![]()
Logs:
<img src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/StackviewComplains.png" width="50%">
Change Priority 1000 as 999
<img src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/ResolveStackViewComplains.png" width="100%">

