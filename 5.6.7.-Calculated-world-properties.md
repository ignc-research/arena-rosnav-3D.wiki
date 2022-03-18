* Angle: This metric determines the angle between obstacles in an environment. The larger the angle, the larger the space, resulting in better mobility
for the robot. With a larger angle, there is an increase in space, so the robot
is more mobile
* Adjusted_mean: The adjusted mean is calculated by dividing the mean by the
variance
* Mean: Average of all angles in the windows of a world
* Variance: Variance of all angles in all windows of a world
* Entropy: The distribution of obstacles in the environment is based on this metric. Near the maximum, this number indicates a high degree of dispersion, which can negatively affect a robot’s performance
* Max-Entropy: Maximum value of entropy
* MapSize: Size of used maps 
* Distance: The distance between obstacles in the whole environment is measured by this metric. We estimate the hallway width of a given map by calculating the distance between obstacles. Here we define a hallways to be the space between obstacles, which is larger than the robot radius
* MinObsDis: Minimum distance between obstacles
* NumObs: Number of obstacles in a world
* OccupancyRatio: A measure of how much space is taken up by obstacles compared to empty space
* obs_ratio: Obs ratio refers to the number of obstacles in relation to the map size.
