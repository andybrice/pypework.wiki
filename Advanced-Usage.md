## Attributes, Methods, & Subscripts in Pipelines ##

To include attributes, methods, or subscripts in pipelines, instantiate a Pypework Placeholder object:

```python
____ = Pypework.Placeholder()
```

Now you can chain together methods with functions like so:

```python
bounding_area = ellipse >> f.bounding_box >> ____.area
```

The placeholder represents the object which is piped into it from the left.

## Attributes, Methods, & Subscripts in Function Calls ##

To include attributes, methods, or subscripts in function calls, instantiate a Pypework Placeholder object and a Partial Catcher object with the current module's scope:

```python
____ = Pypework.Placeholder()
p = Pypework.PartialCatcher(scope = __name__)
```

Append the name of the Partial catcher to any function you want to pipe with Placeholders in its arguments. For instance `multiply` becomes `p.multiply`.

You can now include the placeholder in pipeline function calls to reference attributes, methods, or subscripts of the object piped into the function: 

```python
area = rectangle >> p.multiply(____.width, ____.height)
```

### Input Properties in Calls

Reference properties of the input object as values in function arguments.

```python
square_array = [1,2,3] >> f.tile_array(____.length)

square_array # -> [[1,2,3],
             #     [1,2,3],
             #     [1,2,3]]
```

## Argument Order ##

A Pypework Function Catcher always pipes the input object into the first argument of a function. For instance:

```python
10 >> f.subtract(7) # -> 3
```

In contrast, a Partial Catcher allows to to pipe the input object into any argument or keyword argument by using a Placeholder. Like so:

```python
7 >> p.subtract(10, ____) # -> 3
```