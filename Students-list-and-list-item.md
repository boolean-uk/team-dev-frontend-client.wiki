### How to use component StudentsList 
 Import the component , potentially you will need to change a path from 
```js
 import StudentsList from './StudentsList' 
```
### Render the component

This component requires props, listed below:
```jsx
<StudentsList
students={students}
      setStudents={setStudents}
      cohortId={parseInt(urlParams.id)} (const urlParams = useParams())
      renderAddBtn={Boolean}
      asStudent={Boolean}
      renderInfo={false/'fullInfo'/ 'simpleInfo'}
      renderAllbtn={Boolean}
    />

if asStudent === true <h1> My cohort </h1>  else  <h1> Students </h1>

if renderAddBtn === true will render teacher nav with add button and more button else null.
if renderInfo==='full' displayed cohort name, id, start date and end date, else without dates.

if renderAllbtn === true, render button for all studens, else null
