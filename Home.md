# Global Illumination.

### Overview 
A stochastic path tracer for direct and indirect illumination with simple geometries and basic lighting.

The complete set of features implemented in this project is the following:  Monte Carlo integration, Russian Roulette, ray-object intersections, light-emitting objects (luminaires), indirect illumination, direct illumination, hyper-threading, camera model (perspective and parallel projection), antialiasing, exposure, important sampling, scene parser, and materials (Lambertian, specular, imperfect specular, smooth dialectric, and diffuse-specular surfaces). 




###Camera Model 
The camera model describes how the 3D world (scene) will be projected onto the 2D image plane. For this project, I implemented two camera projections: perspective projection and  orthogonal projection. Each projection selection describes the initial point and the direction of the shooting ray.  The outcome of both projection could be seen in the following image examples in this section. 


