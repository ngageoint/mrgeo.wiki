# Comparison and Benchmarking Plan for MrGeo and Geotrellis

MrGeo and Geotrellis are both platforms for performing calculations on raster data.  They both seems to have similar functionality.  It is important, therefor, to understand how these two system compare.

To do so, we need to set up a set of tasks to perform on both systems and then compare them, as objectively as possible.  At eah step of the plan, results should be written up in regards to ???


## Step 1

Build both systems, from source

Fork the repos, and build the systems

## Step 2


Stand up an AWS cluster with the software running.  

## Step 3


Perform cluster-based processing:

If possible, the source and results should be stored in S3.


Small, medium, large area processing.  The goal is to produce all 

small area = Santiago-aster dataset

medium area - Hannibal through the Alps dataset

large area - world-wide SRTM v3 30m dataset

Perform these steps for all 3 areas and record runtimes and and the resulting image sizes

### Step 3.1

Ingest the source image(s)

### Step 3.2

Perform a gradient slope operation

<pre>
elev = mrgeo.load_image("santiago-aster")
slope = elev.slope("gradient")
</pre>

### Step 3.3

Create a tobler walking friction surface

<pre>
tobler = 6 * ma.pow(2.718281828m -3.5 + ma.abs(slope + 0.05))
tobler = (tobler < 1e-5).con(RasterMapOp.nan(), tobler)
</pre>

### Step 3.4

Create a cost surface

<pre>
cost = tobler.costdist(mrgeo.create_point(-70.538, -33.607), 50000)
</pre>


## Step 4

Write up, as objectively as possible, the pros and cons of working in each platform. Include information about:

 * map algebra functions available in each platform
 * ease of ingesting source imagery
 * ease of accessing imagery and support for OGC standards
