# Install Dependencies

1. In order to run MrGeo, you must first install GDAL version 1.9.2 or later on all nodes in your Hadoop cluster. The same version must be installed on each node. Note that if you are installing a MrGeo build that included only web services, there is no need for Hadoop to be installed, but you do need to have the gdal and gdal-java packages installed.

1. Make sure that when you build MrGeo, you specify the GDAL version that you are installing on your cluster (using -Dgdal.version=<my GDAL version>).


# Install MrGeo

1. Copy the mrgeo tarball on the master node of your cluster. After building MrGeo, you will find this file in the distribution/distribution-tgz/target subdirectory.

1. Create a directory where you wish to install MrGeo and change to that directory.

1. Untar the tarball into that directory.

1. Define the MRGEO_COMMON_HOME environment variable to point to that directory.

1. Define the MRGEO_CONF_DIR environment variable to point to the conf subdirectory in that directory.

1. Copy the color scale files to HDFS by doing the following. Create /mrgeo directory in your HDFS (hadoop fs -mkdir /mrgeo). Change directory to the MrGeo directory. Put the the color-scales directory into HDFS (hadoop fs -put color-scales /mrgeo).

1. Optionally place the MrGeo bin directory in your system PATH.

1. Now you are ready to run the MrGeo command-line as described [[here|Command-line-interface]]
