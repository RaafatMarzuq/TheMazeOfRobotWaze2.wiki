_This class represent a single Fruit object._

**Constructors:**

1. public Fruits(String fruit) - This constructor gets a String and initialize the Fruit attributes from it data.

**Methods:**

1. public int getType() - This method will return the Fruit attribute type which represent a Banana or an Apple.
2. public void setType(int type) - This method gets an argument 'type' and set it to the Fruit attribute type.
3. public double getValue() - This method will return the Fruit attribute value which represent the value of each fruit eaten.
4. public void setValue(double value) - This method gets an argument 'value' and set it to the Fruit attribute value.
5. public Point3D getLocation() - This method will return the Fruit attribute location which represent the Fruit x axis and y axis on the graph. (The Fruit position on the grid).
6. public void setLocation(Point3D location) - This method gets an argument 'location' and set it to the Fruit attribute location.
7. public void fruit_between_nodes(graph g) - This method gets and argument 'g' which represent the graph we are working on, and the method will set the fruit edge source & destination according to the fruit location. 