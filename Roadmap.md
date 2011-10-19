## Roadmap

## Beyond version 1.0.0.0

The future of Data Annotations Extensions will likely evolve to support more complex "optional" validation annotations, including comparison (GreaterThan/LessThan) and relative (Future/Past) validations.  The existing core validation types work "out of the box" with ASP.NET MVC's included jquery.validate.js and jquery.validate.unobtrusive.js, but since I have pushed these files as far as possible, future progress will necessitate adding new custom scripts (for example, jquery.validate.additional-methods.js). These scripts will be optional, but will give you access to powerful client-side validation (maybe even ajax?) that cannot be delivered by the existing "out of the box" MVC validation scripts.

## Possible future validators, take 1...

* Greater than
* Less than
* Future
* Past
* Collections (like, select 2 of these)
* Ajax (? I'll have to look into this)
* [Your idea here]
