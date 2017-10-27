# iOS Swift

## To change the background color of the table view

```swift
tableView.backgroundColor = UIColor(red: 240.0/255.0, green: 240.0/255.0, blue: 240.0/255.0, alpha: 0.2)
```

## To change the background color of the table view cell
You'll need to insert the following line of code in the tableView(_:cellForRowAt:) method. Put the line of code right before return cell :
```swift
cell.backgroundColor = UIColor.clear
```

## change the color of the separators for content rows
Put the following code in the viewDidLoad method
```swift
tableView.separatorColor = UIColor(red: 240.0/255.0, green: 240.0/255.0, blue:
240.0/255.0, alpha: 0.8)
```
## switch view by id
Try this one. Here "LoginViewController" is the storyboardID specified in storyboard.

```swift
let secondViewController = self.storyboard?.instantiateViewControllerWithIdentifier("LoginViewController") as LoginViewController
self.navigationController?.pushViewController(secondViewController, animated: true)
```

## Handler keyboard event

```swift
func respondToKeyboard() {
        self.registerForKeyboardNotifications()
    }
    
    func registerForKeyboardNotifications() {
        NotificationCenter.default.addObserver(self, selector: #selector(keyboardWillShow), name: .UIKeyboardWillShow, object: nil)
        NotificationCenter.default.addObserver(self, selector: #selector(keyboardWillHide), name: .UIKeyboardWillHide, object: nil)
    }
    
    func keyboardWillShow(notification: NSNotification) {
        formRegisterPos = formRegister.frame.origin
        formRegister.frame.origin = CGPoint(x: 0, y: 75)
    }
    
    func keyboardWillHide(notification: NSNotification) {
        formRegister.frame.origin = formRegisterPos
    }
    
```

## Show/hide tableView header
```swift
    override func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        if indexPath.section == 0 {
           
        }
        
        return super.tableView(tableView, heightForRowAt: indexPath)
    }
    
    override func tableView(_ tableView: UITableView, heightForHeaderInSection section: Int) -> CGFloat {
        if (section == 0) {
            return 0.0
        }
        return UITableViewAutomaticDimension
    }
```