## Amsterdam City Airbnb Listings 
In this project i look at amsterdam city airbnb data listings and using CRISP-DM process to analyze the data.

CRISP-DM (Cross-Industry Standard Process for Data Mining) consists of:

1) Business Understanding

2) Data Understanding

3) Data Preparation/ Wrangling

4) Data Modeling

5) Data Evaluation

6) Deployment

### Data

The data can be found [link](http://insideairbnb.com/get-the-data.html). The files of interest for the current analysis are:

detailed_listings: Detailed listings for Amsterdam.

calendar: Detailed calendar data for listings in Amsterdam.

listings: Summarized listings information for Amsterdam.

### Data Understanding

In this section i will try to understand each dataset and get a feeling about the different columns provided
{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 5,
   "metadata": {},
   "outputs": [],
   "source": [
    "# import python libraries\n",
    "import pandas as pd\n",
    "import numpy as np\n",
    "import time \n",
    "import matplotlib.pyplot as plt\n",
    "import seaborn as sns\n",
    "from sklearn.preprocessing import Imputer\n",
    "from sklearn.preprocessing import StandardScaler,MinMaxScaler\n",
    "from datetime import datetime\n",
    "from sklearn.cluster import KMeans\n",
    "from sklearn.preprocessing import minmax_scale\n",
    "\n",
    "%matplotlib inline"
   ]
  }
