My Notes

Esri Profile and Subscriptions [[Go](https://community.esri.com/t5/user/viewprofilepage/user-id/494158)]

Here are the formulas for slider and display offsets
```
var sliderValue = Math.Log((displayValue + 26110) / 26111) / 0.04317;
var displayValue = -26110 + (26111 * Math.Exp(0.04317 * sliderValue));
```

https://stackoverflow.com/q/68567703/139698
