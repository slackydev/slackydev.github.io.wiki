This wiki refers to:
https://gist.github.com/slackydev/9da5b818db0ecd89aa846af999db5314

This solution assumes that you have an anchor that is either perpendicular or parallel to the door. 

**Closed door as parallel to an anchor**

![image](https://github.com/user-attachments/assets/3b05dc9f-d68c-4d5d-8e97-bcf658ad8597)

**Open door as perpendicular to anchor showing it's distance**

![image](https://github.com/user-attachments/assets/bad41b92-d08d-4ee8-b7c3-49bfc7e7a92d)

This is the basis of this concept.

The function itself looks like:
`function IsDoorOpen(Door, Anchor: TPointArray; Split: Double; Inverse: Boolean = False; UseMean: Boolean = False): EDoorState;`

```
  Input: 
  Door:   The TPA of the door
  Anchor: The TPA of the Anchor
  Split:  This is the cutoff-point between a closed and an open door
  Inverse: If the door is not parallel then this should be True (auto False)
  UseMean: Mean may give less accurate distance value, so it may result in (more) false-positives
           But it may be less prone to noisy pixels from color-finding.  
           
  Return `dsOpen` if the door is open based on given input data 
  if the method fails it will return `dsUndefined`, otherwise dsFalse; `ds` is short for doorstate 
```

So for our example we get very a clear cutoff-point.
