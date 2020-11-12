```py
from matplotlib import pyplot as plt
import japanize_matplotlib
import os
from os.path import isdir
from os import mkdir
from os.path import basename
from glob import glob
import re
from re import match as rmatch

def save_plt(plt,plotname,dpi=300):
    """
    プロット後、./plots/以下にpngファイルを番号を振って保存する。
    plt : matplotlibのpyplotオブジェクト
    plotname-> str, プロット名
    """
    # ファイル保存部
    mkdir('./plots') if not isdir('./plots') else None
    exist_pngs = [basename(path) for path in glob(f'./plots/{plotname}*png')]
    exist_pngs = sorted(exist_pngs)
    if exist_pngs:
        pttr = re.compile(plotname+'(\d+)\.png') 
        suffix = rmatch(pttr,exist_pngs[-1])[1]
        plotname += str(int(suffix) + 1)
    plt.savefig(f'./plots/{plotname}.png',dpi=dpi)

```