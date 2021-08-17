## TUTORIAL ##
__If a package can not be installed, using conda install r-package__
1. Tutorial
https://docs.google.com/document/d/1vT4QiUeSAXc2YEU3LOCWgaZvYvUY6Dod3qrCvaUeepg/edit <br>
2. Specific to SC3, SingleCellExperiment object
https://docs.google.com/document/d/1_x12Gta9WsGMA3DUATxG6DypdwuwSNZDK2vr8P3PWrM/edit
3. Plots
https://cedricscherer.netlify.app/2019/08/05/a-ggplot2-tutorial-for-beautiful-plotting-in-r/
4. R for data science: https://r4ds.had.co.nz/transform.html

## TIPS ##
1. Install conda <br>
https://stackoverflow.com/questions/38534383/how-to-set-up-conda-installed-r-for-use-with-rstudio <br>
http://tinyheero.github.io/2016/11/12/bioconductor-conda.html <br>
`conda install -c r rstudio` <br>
`install.packages("png", "/home/user/anaconda3/lib/R/library")`

1. Factor
`https://stackoverflow.com/questions/4329635/levels-in-r-dataframe`

2. Tutorial
http://www.kateto.net/wp-content/uploads/2016/01/NetSciX_2016_Workshop.pdf

3. Fix R no connection
http://tinyheero.github.io/2016/11/12/bioconductor-conda.html

4. Install Seurat with fake hdf5r
https://github.com/UCSF-TI/fake-hdf5r

5. Fix igraph install
https://github.com/igraph/rigraph/issues/274

6. Set paths (temporary)
.libPaths("/usr/local/include") <br>
.libPaths(c( .libPaths(),"/home/vanhoan310/miniconda3/lib/R/library")) <br>
https://stackoverflow.com/questions/15170399/change-r-default-library-path-using-libpaths-in-rprofile-site-fails-to-work

7. Parallel 2 foreach
https://stackoverflow.com/questions/31357439/parallel-foreach-with-two-arguments <br>
https://stackoverflow.com/questions/15170399/change-r-default-library-path-using-libpaths-in-rprofile-site-fails-to-work

8. HDF5
https://pachterlab.github.io/kallisto/local_build.html <br>
install.packages('hdf5r', configure.args = '--with-hdf5=/home/vanhoan310/bin/h5cc')

9. Seurat libpath <br>
export LD_LIBRARY_PATH=/home/vanhoan310/lib:$LD_LIBRARY_PATH

10. Install gsl
 1) Install gsl 2.2 from source: https://coral.ise.lehigh.edu/jild13/2016/07/11/hello/ to /home/vanhoan310/gls <br>
http://www.linuxfromscratch.org/blfs/view/svn/general/gsl.html <br>
 2) Copy file /home/vanhoan310/gls/gsl-config to /usr/bin/gsl-config <br>
 3) Run command CFLAGS="-I/home/vanhoan310/gsl/include" LDFLAGS="-L/home/vanhoan310/gsl/lib -lgsl -lgslcblas" R <br>
 4) install.packages("gsl")

11. My libpath
> .libPaths()
[1] "/home/vanhoan310/R/x86_64-redhat-linux-gnu-library/3.5"
[2] "/usr/lib64/R/library"                                  
[3] "/usr/share/R/library" 

12. Paths and permission 
https://stackoverflow.com/questions/41839214/installation-path-not-writable-r-unable-to-update-packages

12. Install Monocle 3:
a. https://github.com/r-spatial/sf <br>
b. https://github.com/cole-trapnell-lab/monocle3/issues/234 <br>
https://community.rstudio.com/t/installing-gdal-2-0-on-redhat/24793/3 <br>
https://github.com/cole-trapnell-lab/monocle3/issues/234 <br>
Here: https://github.com/cole-trapnell-lab/monocle3/tree/0.1.3 <br>
Fedora pacakges: https://stackoverflow.com/questions/53389181/installing-the-r-package-rgeos-on-linux-geos-config-not-found-or-not-executab <br>

<br>
with gdal 
https://gis.stackexchange.com/questions/263495/how-to-install-gdal-on-centos-7-4

https://gis.stackexchange.com/questions/120101/building-gdal-with-libkml-support/120103#120103


13. Install R 4.0 <br>
https://cran.r-project.org/bin/windows/base/rpatched.html <br>
Install Rtool and R-testing
https://cran.r-project.org/bin/windows/testing/rtools40.html <br>
https://cran.r-project.org/bin/windows/Rtools/
install_github("kthohr/BMR", INSTALL_opts="--no-multiarch") <br>
https://github.com/kthohr/BMR/issues/34

14. Use R script from Rstudio: /opt/R/3.6.3/lib64/R/bin/Rscript

15. GIthub exceed request (need to setup a GITHUB PAT): https://www.youtube.com/watch?v=c14aqVC-Szo&ab_channel=TheCoatlessProfessor

16. GIT PAT
`github_pat(1)` <br>
`Sys.getenv("GITHUB_PAT")` <br>
`Sys.unsetenv("GITHUB_PAT")` <br>
`Sys.getenv("GITHUB_PAT")`

17. Install R 4.1
R41
conda create --name R41
conda activate R41 
# conda install -c conda-forge r-base (avoid error, but not sure) 
conda install -c r r-essentials
# conda install -c conda-forge/label/gcc7 r-base

Install additional yum software using conda, e.g., magic++ with conda. Search for software + annaconda

conda install -c conda-forge r-rcpp
conda install -c conda-forge boost-cpp
conda install -c conda-forge imagemagick
conda install -c anaconda xz
conda install -c anaconda gmp

Connect to the Rstudio
https://github.com/grst/rstudio-server-conda
(need to restart R studio)

Some packages need install with conda, e.g., 
conda install -c conda-forge r-cairo



Source activate R41
./local/serv port
