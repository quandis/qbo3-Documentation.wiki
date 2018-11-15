## Form Validation

QBO uses Mootool's [Validators](https://mootools.net/blog/2010/04/30/more-than-meets-the-eye-form-validator) pattern for form field validation. The `qbo.Validation.js` implements a `Validator` behavior.

### Hard and Soft Validators

Hard validators require the field meet the validator data conditions, regardless of business conditions. For example, one may not enter 'abc' into a money field, regardless of circumstance. Examples of hard validators include: `qbo-money`, `qbo-int`, `qbo-numeric`, `qbo-percent`, `qbo-phone`, `qbo-ssn`, `qbo-zip`, `qbo-date`.

Soft validators require the field meet the validator data conditions, but will allow a user to bypass the requirement in some situations. For example, a complex form with dozens of fields might require a user to gather the data across multiple visits, and save the form between visits. In this case, a `required` validator will warn the user that the field has not been filled out, but may allow the user to save the form so they can return to it later. Examples of soft validators include: `required`, `equality-validator`, `range-validator-quantity`, `range-validator-percent`, `lessthan-validator`, `greaterthan-validator`. 

> For a validator to be considered a “soft” validator, it must be included in the “softValidators” array within the “Validator” behavior defined in qbo.Validation.js.

It is common for an input to have both hard and soft validators.  For instance, an input can be a date field, requiring a hard money validation, and it can be required, which is a soft validation.  

```
<form data-behavior="Validator">
  <input name="MyField" class="required qbo-money"/> 
  <button type="submit" class="pause">Pause</button>
  <button type="submit" class="save">Save</button>
</form>
```

In this example, the Pause button will require only hard validators to pass, while the Save button will require both hard and soft validators to pass.

### Justifications

Some elements in a form may have business rules attached to them. For example, an appraisal form might require comparable sales be within a few miles of the subject property, which is usually reasonable, unless the subject property is in a rural area. QBO can enable users to bypass such a business rule with a `justification`. The `justification` behavior will allow a user to bypass a validator if they enter a reason the validation cannot be met. 