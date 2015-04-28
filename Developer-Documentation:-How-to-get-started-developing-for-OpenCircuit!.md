# Tools

##### Xcode (Required)

https://developer.apple.com/xcode/ 

Warning: The code was written in iOS SDK 8.3 Xcode 6.0 or higher  

Our code is completed in Objective-C. Future versions may be in Swift, but for now we are working with Objective-C.

# Get and Run code!

1) "Clone to Desktop" or Download Code

2) Open OpenCircuit.xcodeproj project file

3) At the top right of the Xcode window select the device you like to run on. 

4) Press the run arrow to build and run OpenCircuit app

# Contributing 

## How to add an component!

1) Create the image in the .png format to represent your component. Then copy it to your project directory, if this is not done it would load correctly onto your device.  

2) Add the component name to the components name array in the OCActionSheetPickerView uipickerview in the addButtonPressed selector. 

3) Finally add the following code to the  -(void)actionSheetPickerView:(OCActionSheetPickerView *)pickerView didSelectTitles:(NSArray *)titles method
<pre>
if ([str isEqualToString:@"componentname"]) {
        MovableView *movableViewImage = [[MovableView alloc] initWithFrame:CGRectMake(0, 0, 60, 20)];
        UIImageView *component = [[UIImageView alloc] initWithFrame:CGRectMake(0, 0, 60, 20)];
        component.image = [UIImage imageNamed:@"componentname.png"];
        UILabel *label = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, 60, 10)];
        label.text = title;
        [label setFont:[UIFont systemFontOfSize:8]];
        label.textAlignment = NSTextAlignmentCenter;
        component.backgroundColor = [UIColor redColor];
        [movableViewImage addSubview:component];
        [movableViewImage addSubview:label];
        movableViewImage.backgroundColor = [UIColor clearColor];
        [xview addSubview:movableViewImage];
    }
</pre>  

If you would like to contribute in other ways, such as adding new functionality that we have described in our Planned Features wiki page or other functionality or features you think up on your own, please contact us either using the contact email below, or by posting in our Google Group mailing list,  https://groups.google.com/d/forum/open-circuit-mailing-list. We love to hear from developers of all skill levels, and welcome any help we can get! Also, feel free to make use of our issue tracker on GitHub to let us know of any requested changes you'd like to be made to OpenCircuit.