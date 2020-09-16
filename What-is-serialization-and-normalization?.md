When serializing an object, we're converting it into a common format. It consists of two steps,
normalization and encoding normalized data.

Serialization of an object is visualized on the right side of the above visual. 

![visual_diagram](https://symfony.com/doc/current/_images/components/serializer/serializer_workflow.svg)

_(Source: [Symfony Serializer](https://symfony.com/doc/current/components/serializer.html))_

You can call each step separately (normalize, encode) or directly serialize an entire object.
