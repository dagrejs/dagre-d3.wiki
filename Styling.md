There are a number of ways to style graphs with dagre-d3. The following sections describe different strategies and describe their pros and cons. 

## Style attributes in the input graph

Style attributes set on nodes and edges in the input graph are applied to their associated elements in the rendered graph. The following table describes the attributes that can be set.

Object type | Attribute  | Description
------------|------------|------------
Node        | style      | Sets the `style` attribute of the `rect` elements created in the rendered graph. Not used if the node uses the `useDef` feature.
Node        | labelStyle | Sets the `style` attribute of the `text` elements created for each node label in the rendered graph. Not used if the node uses the `useDef` feature or if the label is an HTML label.
Edge        | style      | Sets the `style` attribute of the `path` elements created in the rendered graph.
Edge        | labelStyle | Sets the `style` attribute of the `text` elements created for each edge label in the rendered graph. Not used if the label is an HTML label.

## CSS

## Style attributes in the rendered SVG

## Custom shapes

