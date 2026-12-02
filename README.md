# -
Входе практического проекта были выполнены задачи:
Выявление из каких источников к нам идёт самый целевой трафик. 
Какие авто пользуются наибольшим спросом Стоит ли нам увеличивать своё присутствие в соцсетях и давать там больше рекламы.
import pandas as pd
import missingno as msno
import numpy as np
from scipy import stats
from matplotlib import pyplot
import matplotlib.pyplot as plt
df = pd.read_csv('dataset.csv')
df.head()
df.info()
