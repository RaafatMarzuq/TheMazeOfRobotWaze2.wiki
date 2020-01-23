_This class represent a single Robot object._

**Constructors:**

1. public Robots(int id) - This constructor gets an argument 'id' and initialize the Robot id, location & destination attributes.
2. public Robots(String JSORobots) - This method gets an argument JSORobots which represent the JSON file and initialize
a Robot object from the data received by the JSON file.

**Methods:**

1. public double getSpeed() - This method will return the Robot attribute speed.
2. public void setSpeed(double speed) - This method gets an argument 'speed' and set it the Robot attribute speed.
3. public void setId(int id) - This method gets an argument 'id' and set it to the Robot attribute id.
4. public int getSrc() - This method will return the Robot attribute source.
5. public void setSrc(int src) - This method gets an argument 'src' and set it to the Robot attribute source.
6. public int getDest() - This method will return the Robot attribute destination. 
7. public void setDest(int dest) - This method gets an argument 'dest' and set it to the Robot attribute destination.
8. public int getId() - This method will return the Robot attribute id.
9. public double get_points() - This method will return the Robot attribute points, which represent the value of all the fruits the Robot ate.
10. public void set_points(double _points) - This method gets an argument '_points' and set it to the Robot attribute points.
11. public Point3D getLocation() - This method will return the Robot attribute location, which represent the x axis and y axis on the graph. (Robot position in the grid).
12. public void setLocation(Point3D location) - This method gets an argument '_location' and set it to the Robot attribute location.