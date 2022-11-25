# How to use the component `TeachersList`

### Import the component - Be aware that you may need to replace this navigation path!
```js
import TeachersList from '../../teachersList/TeachersLst.js'
```

### Render the component giving it some props
```jsx
<CohortsList 
   renderHeader={Boolean}
   renderAddButton={Boolean}
/>
```

### Table of Props
| Props | Description |
| ----------- | ----------- |
| renderHeader | h2 "`Teachers`" if true, `null` if false |

The `renderHeader` will either render _Cohorts_ as its title, or render nothing as a Header
The `renderAddButton` will either render _Add Cohort_ button or not.




Easy huh? 🧙‍♂️


### Where to find the `.js` file
> team-dev-frontend-client > src > components > cohortsList
