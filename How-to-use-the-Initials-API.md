# The team Cohort page have been using the Api from [DiceBear](https://avatars.dicebear.com)(no longer needed, own component made)
It returns us the svg of the given name and surname.
_Easy to use_

### Docs for the API in more Details [here](https://avatars.dicebear.com/styles/initials)

### How to use it:
The `url` must be put as the `src` of the `<img>`
```jsx
<img src="https://avatars.dicebear.com/api/initials/YOURNAMEHERE.svg" />
```
It will return the initials YO
![image](https://user-images.githubusercontent.com/71110718/204271418-686dc9f5-ca65-4c13-8cf1-edda092c6794.png)

_Replace_ `YOURNAMEHERE` with the name you want to receive the initials from.
example:
```jsx
<img src={`https://avatars.dicebear.com/api/initials/${student.name}.svg`} />
```


