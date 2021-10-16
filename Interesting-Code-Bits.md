## For handling errors on a form:

We used to do set a state that would keep track of if there were errors. If that array had length then the submit button was disabled:
```
const [name, setName] = useState('');
const [errors, setErrors] = useState([]);

useEffect(() => {
   let newErrors = [];
   if (name.length < 2 ) newErrors.push("Name must be at least 3 characters")
   setErrors(newErrors)
}, [name])
...

<button disabled={errors.length} >Submit </button>
```

I've never liked how this caused the errors to all show up on the first render before the user had added any input. So I added a separate state to instead show/hide the block of errors. The first time the user hits submit, the error messages are revealed (if they exist). The submit button is never disabled, but the handling of the submit will have no effect if errors has length.
The only downside to this is that the submit button is not disabled/greyed out if errors are present. But I think its a good tradeoff since the user is not told 'you filled out the form wrong, fix these errors' before they have interacted with the form.

```
const [errors, setErrors] = useState([]);
const [ errorsHidden, setErrorsHidden ] = useState(true);

const handleSubmit = (e) => {
    setErrorsHidden(false)
    if(errors.length > 0){
        return
    }...
...

<div hidden={errorsHidden}>
   {errors.map((error, ind) => (
       <div className='cc-error' key={ind}>{error}</div>
   ))}
</div>
```
---

