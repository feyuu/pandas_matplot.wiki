# groupbyオブジェクトをbarプロットする例

- axsのAxesオブジェクトにそれぞれプロットしていく
- plt.subplotsの引数はncolsとnrowsで指定
- plotのスタイルは`plt.style.use()`で指定
- ax.bar()
  - 引数`x`は棒グラフのx軸となる各項目のリスト
  - `height`はyの値
- `ax.xaxis.set_major_formatter`
  - `from matplotlib import ticker`のオブジェクトを指定する
  - `ticker.NullFormatter()`でAxisのtick(軸の一番小さい線とその文字)を消す
- `ax.set_***`
  - `xlabel`, `ylabel`
  - `xlim`. `ylim`

```py
fig,axs = plt.subplots(ncols=3,nrows=1,figsize=(10,5))
plt.style.use('seaborn')
for i in range(len(grp_df)):
    axs[i].bar(x=grp_df.columns,height=grp_df.iloc[i])
    axs[i].xaxis.set_major_formatter(ticker.NullFormatter())
    
    axs[i].set_title(grp_df.index[i])
    axs[i].set_xlabel('criteria')
    axs[i].set_ylabel('value')
    axs[i].set_ylim(0,10)
    axs[i].grid()
    axs[i].legend(labels=grp_df.columns)
fig.suptitle("devied by species")
fig.tight_layout()
fig.show()
```