This section of the standard comprises what should be considered the standard coding elements that are required to ensure a high level of technical interoperability between shared Django Code.
## General 
* manage.py file MUST not be editted without arquitect consent
* to add any app, middleware, Static Files or other lines that goes into settings.py MAY be consulted with the arquitect first.
* Developers might divide the VirtualEnviroment from the proyect

## View style
* In Django views, the first parameter in a view function should be called request.
`def my_view(request, foo):# ...`
* All methods created in View file MUST follow snake_case
* Variables MUST follow snake_case
## Model style
* Field names should be all lowercase, using underscores instead of camelCase.
* The class Meta should appear after the fields are defined, with a single blank line separating the fields and the class definition.
* The order of model inner classes and standard methods should be as follows (noting that these are not all required):
