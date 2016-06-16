## Logistical Information, Project Demos, etc.

* No class 6.23.16
* Review of exercise / homework from Lecture 6

## Topic of the Week - Scientific Python with matplotlib and numpy

### Overview

* This week will be a little different in that we will be spending most of our time coding and working with scientific Python modules; namely, matplotlib and numpy

    * matplotlib is a very useful graphical plotting library that can be used to display all sorts of mathematical / scientific graphs, charts, data, etc.
    * numpy adds some core mathematical functions to Python, but more importantly, adds the concept of an "array", or "matrix" to Python. Also, it is built in C, so it is very fast, similar to native Python functions.

* There is some weirdness here though. The scientific community supports a few specialized distributions of Python aimed specifically at scientific computing. These distros (similar to Linux distros) have package managers and environment managers associated with them, similar to virtualenv and pip.

    * Note that you CAN install matplotlib and numpy into your virtualenvs, but I have not tried it lately. The last time I did, it errored out on me due to missing graphics libraries. For the purpose of today's tutorial, I'd suggest you stick with the package manager approach below.
* Today, we'll be installing the Anaconda distribution. As mentioned, Anaconda manages its own special set of Scientific Python environments. We will then create some sample plots in matplotlib and make sure those display. Finally, we'll take a look at some common things one might want to do with numpy. If we have time, we will look at the homework exercise, which uses numpy to convert an image to ASCII art!

### Installation

* Make sure you have roughly 2 GB of hard disk space free for this.

* https://www.continuum.io/downloads

    * Pick the appropriate version to install depending on if you are on a Mac or Windows.

* Once downloaded, double-click the package to install it

    * I installed mine to /Users/czacny/Anaconda
* Once installed, open up a command prompt and run:
        
        conda --version

* Assuming that doesn't return an error, run:

        conda update conda

* Once that updates and completes, create a new "environment". Here is how I did mine:

        conda create --name sciencetest python=3

* Now to activate it, run:

        source activate sciencetest

* Finally, let's install matplotlib into your newly created environment:

        conda install matplotlib

### Basic matplotlib

* Before we begin - this tutorial is based on: http://matplotlib.org/users/pyplot_tutorial.html. Read that guide for more in-depth information!

* Now that you have matplotlib installed, let's get it to display something. In your command line terminal, double-check that your environment is activated; you should see some parentheses around the environment name, then your prompt. For example, mine looks like:

        ((sciencetest)) ✔ czacny 2016.06.15::15:09:01 ~ >

* Start up your new python interpreter by just doing:

        python

* Now, enter this code (note that the initial import of matplotlib will take 2-3 minutes; maybe more depending on your machine):

        import matplotlib.pyplot as plt
        plt.plot([1,2,3,4])
        plt.ylabel('some numbers')
        plt.show()

* You should see a basic graph based on the coordinates you entered above. 

* Some other notes:
    
    * If you only pass in a single array, such as we did above, matplotlib assumes it is a sequence of y values and generates the x values for you. The x vector is based on the range() function, which starts at 0 and increments by 1. Hence we see the x-coordinates as in the image.
    * The list that is passed in above is converted to a numpy array before displaying. We'll talk about numpy now.

### Basic numpy

* Consider the scenario: you want to import data from data file into a 2-D data structure using Python. Let's consider the file represents a diagonal line as such:

        001
        010
        100

* Using native Python (no numpy, or other modules) how would you do this? The likely answer is that it would look like a list of lists. If you attempt to print it though, the representation is all on one line. Pretty nasty. There must be a better way!

        >>> import numpy
        >>> my_array = numpy.array([(0,0,1), (0,1,0), (1,0,0)])
        >>> print(my_array)
        [[0 0 1]
         [0 1 0]
         [1 0 0]]

* There are some other cool things you can do with numpy too:

    * From a math perspective, you have all standard Matrix properties (addition, multiplication, transposition, etc)

            Create a 3x4 random number array:
            >>> my_array = numpy.random.random((3,4))
            >>> print(my_array)
            [[ 0.87327929  0.13214761  0.01279494  0.03702605]
             [ 0.35289392  0.36343889  0.31321508  0.65041862]
             [ 0.61495273  0.94739739  0.00456407  0.24221712]]

    * Hmm. Let's make those numbers whole numbers.

            my_array = numpy.floor(numpy.random.random((3,4)))

            >>> print(my_array)
            [[ 0.  0.  0.  0.]
             [ 0.  0.  0.  0.]
             [ 0.  0.  0.  0.]]

    * floor() rounded down to zero. What we need is to multiply the matrix by a constant before we call floor to get some larger values to work with.

            >>> my_array = numpy.floor(10*numpy.random.random((3,4)))
            >>> print(my_array)
            [[ 3.  0.  2.  9.]
             [ 1.  3.  1.  4.]
             [ 0.  5.  5.  0.]]

    * Cool! Let's do some matrix addition:

            >>> my_array2 = numpy.floor(10*numpy.random.random((3,4)))
            >>> my_array + my_array2
            array([[  9.,   4.,  11.,  18.],
                   [  8.,   3.,   2.,   8.],
                   [  3.,   6.,   9.,   6.]])

    * Finally, let's use numpy to solve systems of linear equations (Linear Algebra concept).

            3x + y = 9 
            and 
            x + 2y = 8

    * First, remember that any solution to the above equations is some 2d point that satisfies the equation.

            3x + y = 9

            Some solutions might be: (0,9), (1, 6), (2, 3), etc.

            x + 2y = 8

            Some solutions might be: (0, 4), (2, 3), (4, 4), etc.

    * By plugging in the above values, we can see that a common solution for those two equations is: (2, 3).

    * We can use numpy to calculate that (2, 3) for us. There is a numpy.linalg.solve() function.

    * To use solve() we need to calculate a coefficient matrix from the two equations. Per https://en.wikipedia.org/wiki/Coefficient_matrix, that would be something like this:

            3 * x0 + x1 = 9 
            and 
            x0 + 2 * x1 = 8

            coeffcient_matrix = numpy.array([[3,1], [1,2]])

    * Then, we need the dependent variable values:

            dependent_variable_values = numpy.array([9,8])

    * Finally, we solve:

            solution = numpy.linalg.solve(coeffcient_matrix, dependent_variable_values)
            print(solution)
            array([ 2.,  3.])

## Workshop / Homework

* Now that you have an overview of some scientific modules, let's use one of them, numpy, to do something fun. Let's take an image and convert it to ASCII art. 

### Setup

* Take your conda environment, activate it as above if you haven't already, and install [Pillow](https://pypi.python.org/pypi/Pillow). Pillow is a fork of the [Python Imaging Library](http://www.pythonware.com/products/pil/). It will allow you to read in various image formats (jpg, png, etc) and read / manipulate their data.

        conda install pillow

* Go to https://github.com/chriszacny/pp/blob/master/ascii/ascii.py and download that file to somewhere on your machine. You'll also want to download python-logo.png too. Use it as such:

			((sciencetest)) ✔ czacny 2016.06.16::11:50:23 ~/Development/mm.repo/Apollo/operational/python/scratchwork (master) > python ascii.py --file python-logo.png --cols 100
			generating ASCII art...
			input image dims: 211 x 61
			cols: 100, rows: 12
			tile dims: 2 x 4
			ASCII art written to out.txt
			((sciencetest)) ✔ czacny 2016.06.16::11:51:38 ~/Development/mm.repo/Apollo/operational/python/scratchwork (master) > cat out.txt 
			@@@@@@##******###%@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@#**#@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@%@
			@@@@@#*+**+*******%@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@##%@@#**#@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@%####
			@@@@%#************###%@@@@@@@@@@%%%%%@@@@@@%@@@@@@%%@@#**%#@#**#@%%%@@@@@@%%%%%@@@@@@%@%%%%@@@@@%@%%
			%*++++++**********=:::-*@@@@@@##**##***%@@**%@@@@%**%%#**##@#***###**#%%%#**###*##@@#**###**#@@@@@@@
			+++++************#:::::-*@@@@%**%%@@@#**#@**%@@@@%**%@#**%@@#**%@@@%**%#**##@@@%**%%**%@@@#**%@@@@@@
			+++****+=-----==-:::::::*@@@@%**%%@@@%**%%**%@@@@%**%@#**%@@#**#@@@%**%#**%@@@@%**#%**%@@@#**%@@@@@@
			*+****-.:::::::::::::::=*@@@@%**#%@@@***%#**#@@@##**%@#**%@@#**#@@@%**%+#*#%@@%#**%%**%@@@#**%@@@@@@
			#****#.::::::::::::::-=#@@@@@%**####*##@@@%##*####**%@%##*#@%##%@@@%##%#@########%%%##%@@@%##%@@@@@@
			@@%@@#:::::::::-::#%%%@@@@@@@%**%%@@%@@@@@@@%@@%%#*##@@@@@@@@@%@@@@@@%@@@@@@%@@@@@@@%@@@@@@%@@@@@@@@
			@@@@@*=:::::::==:=%@@@@@@@@@@%**%%@@@@@@@@@@@###**#%@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
			@@@@@@%%+======+#%@@@@@@@@@@@@@%@@@@@@@@@@@@@%%%%@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
			@@@@@@%#*+===+**##@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

### Experiments

* "Run the program with the command line option --scale 1.0. How does the resulting image look? Experiment with different values for scale. Copy the output to a text editor and try setting the text to different (fixed-width) fonts to see how doing so affects the appearance of the final image." 

* "Add the command line option --invert to the program to invert the ASCII art input values so that black appears white, and vice versa. (Hint: try subtracting the tile brightness value from 255 during lookup.)"

## References

Venkitachalam, Mahesh (2015-10-28). Python Playground: Geeky Projects for the Curious Programmer (p. 98, 100). No Starch Press. Kindle Edition. 

* The above ascii art project was used from this book. Pick up the Kindle version for some other fun projects! 