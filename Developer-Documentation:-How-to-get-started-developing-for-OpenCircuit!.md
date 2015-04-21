
# How to add an component!

##### 1) Create the image in the .png format to represent your component.

##### 2) Add the component name to the components name array in the OCActionSheetPickerView uipickerview in the addButtonPressed selector. 

##### 3) Finally add the following code to the  -(void)actionSheetPickerView:(OCActionSheetPickerView *)pickerView didSelectTitles:(NSArray *)titles method
<pre>
if ([str isEqualToString:@"Wire"]) {
        MovableView *movableViewImage = [[MovableView alloc] initWithFrame:CGRectMake(0, 0, 60, 20)];
        UIImageView *component = [[UIImageView alloc] initWithFrame:CGRectMake(0, 0, 60, 20)];
        component.image = [UIImage imageNamed:@"Wire.png"];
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