ValueError: DataFrame.dtypes for data must be int, float or bool.

LightGBM側では int型、float型、bool型のみ受け取ることのできるデータ型として対応している。
str型をそれに変換してやる必要があるみたい。

LightGBMではCategorical Featureという形式で数値型以外のデータを読み込めるようになっている。

LightGBMのtrain APIでは以下のようにオプションが設定できるようになっている。

>categorical_feature (list of strings or int, or 'auto', optional (default="auto")) – Categorical features. If list of int, interpreted as indices. If list of strings, interpreted as feature names (need to specify feature_name as well). If ‘auto’ and data is pandas DataFrame, pandas unordered categorical columns are used. All values in categorical features should be less than int32 max value (2147483647). Large values could be memory consuming. Consider using consecutive integers starting from zero. All negative values in categorical features will be treated as missing values. The output cannot be monotonically constrained with respect to a categorical feature.

>categorical_feature（文字列またはintのリスト、または'auto' 、オプション（default = "auto" ））–カテゴリカル機能。intのリストの場合、インデックスとして解釈されます。文字列のリストの場合、機能名として解釈されます（feature_name同様に指定する必要があります）。'auto'でデータがpandasDataFrameの場合、pandasの順序付けされていないカテゴリ列が使用されます。カテゴリカルフィーチャのすべての値は、int32の最大値（2147483647）未満である必要があります。大きな値はメモリを消費する可能性があります。ゼロから始まる連続した整数の使用を検討してください。カテゴリカルフィーチャのすべての負の値は、欠落値として扱われます。出力は、カテゴリカル特徴に関して単調に制約することはできません。

特定の型を抽出するには
`df.select_dtypes(include=int)`

型を変換するには
`df.loc[:,columns] = df.loc[:,columns].astype('category')`

TypeError: Wrong type(method) for label.
It should be list, numpy 1-D array or pandas Series

LightGBMError: Do not support special JSON characters in feature name.

,[]{}:がcolumn名に使われている
