This section of the standard comprises what should be considered the standard coding elements that are required to ensure a high level of technical interoperability between shared Django Code.

## View style
In Django views, the first parameter in a view function should be called request.
`def my_view(request, foo):
    # ...`

