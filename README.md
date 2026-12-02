# -
Входе практического проекта были выполнены задачи:
Выявление из каких источников к нам идёт самый целевой трафик. 
Какие авто пользуются наибольшим спросом Стоит ли нам увеличивать своё присутствие в соцсетях и давать там больше рекламы.

Вывод по результату анализа :

По результатам анализа выявлены значимые различия в конверсии (CR) в целевые события:

органический трафик и платный трафик;

мобильный трафик и десктопный трафик;

трафик из городов присутствия (Москва и область, Санкт‑Петербург) и трафик из других регионов.

Ключевые показатели:

наиболее целевой источник — link;

самая эффективная рекламная кампания — TOSjvKcurFlcKJijjpYP;

оптимальные параметры аудитории: desktop‑устройства, город Islamabad

самый востребованный автомобиль — Renault Arkana;

конверсия социальных сетей на уровне других каналов — масштабное наращивание бюджета нецелесообразно, но требуется поддержание текущих вложений.

import pandas as pd
import missingno as msno
import numpy as np
from scipy import stats
from matplotlib import pyplot
import matplotlib.pyplot as plt

df = pd.read_csv('dataset.csv')
df.head()
df.info()

df['hit_date'] = pd.to_datetime(df['hit_date'])

df['client_id'] = df['client_id'].astype('object')

grouped = df.groupby(['hit_date','is_organic']).agg(sum_target=('target', 'sum'), count_sessions=('session_id', 'count')).reset_index()
grouped

grouped['conversion_rate'] = (grouped['sum_target'] / grouped['count_sessions']) * 100
result = grouped.pivot_table(
    index='hit_date',
    columns='is_organic',
    values='conversion_rate',
).reset_index()

result.columns = ['hit_date', 'cr_false', 'cr_true']
print(result.head())

result

pyplot.hist(result.cr_false)

pyplot.hist(result.cr_true)

Запустить тест Шапиро - Уилка на выборке

stats.shapiro(result.cr_true)
stats.levene(result.cr_false, result.cr_true)

Применяем тест Манна — Уитни:
выборки и наблюдения внутри выборок независимы; выборки не подчиняются нормальному распределению.

stats.mannwhitneyu(result.cr_false, result.cr_true)

Вывод: отвергаем нулевую гипотезу. Есть статистически значимое различие между органическим трафиком и платного с точки зрения CR в целевые события.

НО Трафик с мобильных устройств не отличается от трафика с десктопных устройств с точки зрения CR (Conversion Rate)   в целевые события.

Н1 Трафик с мобильных устройств отличается от трафика с десктопных устройств с точки зрения CR (Conversion Rate)   в целевые события.

df['is_mobile'] = [*map(lambda x: True if x in ['mobile'] else False, df['device_category'].values)]

grouped = df.groupby(['hit_date','is_mobile']).agg(sum_target=('target', 'sum'), count_sessions=('session_id', 'count')).reset_index()
grouped

grouped['conversion_rate'] = (grouped['sum_target'] / grouped['count_sessions']) * 100
result = grouped.pivot_table(
    index='hit_date',
    columns='is_mobile',
    values='conversion_rate',
).reset_index()
result.columns = ['hit_date', 'cr_false', 'cr_true']
print(result.head())

pyplot.hist(result.cr_false)

pyplot.hist(result.cr_true)

Тест Шапиро - Уилка на выборке

stats.shapiro(result.cr_false)

stats.shapiro(result.cr_true)

stats.levene(result.cr_false, result.cr_true)

Применяем тест Манна — Уитни:

выборки и наблюдения внутри выборок независимы; выборки не подчиняются нормальному распределению.

stats.mannwhitneyu(result.cr_false, result.cr_true)

Вывод: отвергаем нулевую гипотезу. Есть статистически значимое различие между Трафиком с мобильных устройств и с десктопных устройств с точки зрения CR в целевые события.

H0 Трафик из городов присутствия (Москва и область, Санкт-Петербург)  не отличается от трафика из иных регионов с точки зрения CR (Conversion Rate) в целевые события.

H1 Трафик из городов присутствия (Москва и область, Санкт-Петербург) отличается от трафика из иных регионов с точки зрения CR (Conversion Rate) в целевые события.

pattern = r'(?i)^(moscow(\s+(city|oblast|region))?|mo(\s+oblast)?|st\.?\s*petersburg|saint\s+petersburg|spb)$'

mask = df['geo_city'].astype(str).str.contains(pattern, na=False)
filtered_df = df[mask].copy()
unique_values = filtered_df['geo_city'].unique()
print(sorted(unique_values))

df['is_moscow_spb'] = [*map(lambda x: True if x in ['Moscow', 'Saint Petersburg','St. Petersburg'] else False, df['geo_city'].values)]

grouped = df.groupby(['hit_date','is_moscow_spb']).agg(sum_target=('target', 'sum'), count_sessions=('session_id', 'count')).reset_index()
grouped

grouped['conversion_rate'] = (grouped['sum_target'] / grouped['count_sessions']) * 100
result = grouped.pivot_table(
    index='hit_date',
    columns='is_moscow_spb',
    values='conversion_rate',
).reset_index()
result.columns = ['hit_date', 'cr_false', 'cr_true']
print(result.head())

pyplot.hist(result.cr_false)

pyplot.hist(result.cr_true)

Запустить тест Шапиро - Уилка на выборке

stats.shapiro(result.cr_false)

stats.shapiro(result.cr_true)

stats.levene(result.cr_false, result.cr_true)

Применяем тест Манна — Уитни:

выборки и наблюдения внутри выборок независимыодна из выборок ки не подчиняются нормальному распределению.

stats.mannwhitneyu(result.cr_false, result.cr_true)

Вывод: отвергаем нулевую гипотезу. Есть статистически значимое различие трафика между городов присутствия (Москва и область, Санкт-Петербург) от трафика из иных регионов с точки зрения CR в целевые события.

Из каких источников / кампаний / устройств / локаций к нам идёт самый целевой трафик (и с точки зрения объёма трафика, и с точки зрения CR)?

def calc_cr(df, attribute, visit_threshold):
    df_temp = df.groupby([attribute]).agg({'target':'sum', 'session_id':'nunique'}).reset_index()
    df_temp['cr'] = round(100 * df_temp['target']/ df_temp['session_id'], 2)
    df_temp = df_temp.rename(columns = {'target':'target_visit', 'session_id':'visit_count'})
    df_temp = df_temp.loc[df_temp['visit_count'] >= visit_threshold].sort_values(by=['cr'], ascending = False).reset_index(drop=True)
    return df_temp

    for col in ['utm_medium', 'utm_campaign', 'device_category' ,'geo_city']:
    print(f'Тор-5 for {col}:')
    result = calc_cr(df, col, visit_threshold=10) 
    print(result.head(5).to_markdown(index=False))
    print()

  col = 'utm_medium'
result = calc_cr(df, col, visit_threshold=10)
top_5 = result.head(5)

plt.figure(figsize=(10, 5))
bars = plt.barh(top_5[col], top_5['cr'], color='skyblue', edgecolor='navy', alpha=0.8)
plt.title(f'Top-5 {col.replace("_", " ").title()} by CR', fontsize=14, fontweight='bold')
plt.xlabel('Conversion Rate (%)', fontsize=12)
plt.ylabel(col.replace('_', ' ').title(), fontsize=12)

for bar in bars:
    width = bar.get_width()
    plt.text(width + 0.5, bar.get_y() + bar.get_height()/2,
             f'{width:.2f}%', ha='left', va='center', fontweight='bold')


plt.grid(axis='x', alpha=0.3)
plt.tight_layout()
plt.show()

col = 'utm_campaign'
result = calc_cr(df, col, visit_threshold=10)
top_5 = result.head(5)


plt.figure(figsize=(10, 5))
bars = plt.barh(top_5[col], top_5['cr'], color='lightgreen', edgecolor='darkgreen', alpha=0.8)
plt.title(f'Top-5 {col.replace("_", " ").title()} by CR', fontsize=14, fontweight='bold')
plt.xlabel('Conversion Rate (%)', fontsize=12)
plt.ylabel(col.replace('_', ' ').title(), fontsize=12)

for bar in bars:
    width = bar.get_width()
    plt.text(width + 0.5, bar.get_y() + bar.get_height()/2,
             f'{width:.2f}%', ha='left', va='center', fontweight='bold')

plt.grid(axis='x', alpha=0.3)
plt.tight_layout()
plt.show()

col = 'device_category'
result = calc_cr(df, col, visit_threshold=10)
top_5 = result.head(5)

plt.figure(figsize=(10, 4))
bars = plt.barh(top_5[col], top_5['cr'], color='lightcoral', edgecolor='darkred', alpha=0.8)
plt.title(f'Top-5 {col.replace("_", " ").title()} by CR', fontsize=14, fontweight='bold')
plt.xlabel('Conversion Rate (%)', fontsize=12)
plt.ylabel(col.replace('_', ' ').title(), fontsize=12)

for bar in bars:
    width = bar.get_width()
    plt.text(width + 0.1, bar.get_y() + bar.get_height()/2,
             f'{width:.2f}%', ha='left', va='center', fontweight='bold')

plt.grid(axis='x', alpha=0.3)
plt.tight_layout()
plt.show()

col = 'geo_city'
result = calc_cr(df, col, visit_threshold=10)
top_5 = result.head(5)

plt.figure(figsize=(10, 5))
bars = plt.barh(top_5[col], top_5['cr'], color='gold', edgecolor='black', alpha=0.8)
plt.title(f'Top-5 {col.replace("_", " ").title()} by CR', fontsize=14, fontweight='bold')
plt.xlabel('Conversion Rate (%)', fontsize=12)
plt.ylabel(col.replace('_', ' ').title(), fontsize=12)

for bar in bars:
    width = bar.get_width()
    plt.text(width + 0.2, bar.get_y() + bar.get_height()/2,
             f'{width:.2f}%', ha='left', va='center', fontweight='bold')

plt.grid(axis='x', alpha=0.3)
plt.tight_layout()
plt.show()

Какие авто пользуются наибольшим спросом? У каких авто самый лучший показатель CR (Conversion Rate) в целевые события?

for col in ['car']:
    print(f'Тор-5 for {col}:')
    result = calc_cr(df, col, visit_threshold=10)  
    print(result.head(5).to_markdown(index=False))
    print() 

    result = calc_cr(df, 'car', visit_threshold=10)
top_5 = result.head(5)

plt.figure(figsize=(8, 8))
plt.pie(
    top_5['cr'],           
    labels=top_5['car'],  
    autopct='%1.1f%%'  
)
plt.title('Top-5 Cars by Conversion Rate')  
plt.axis('equal')  
plt.show()  

Стоит ли нам увеличивать своё присутствие в соцсетях и давать там больше рекламы?

df['is_social_networks'] = [*map(lambda x: True if x in ['QxAxdyPLuQMEcrdZWdWb', 'MvfHsxITijuriZxsqZqt', 'ISrKoXQCxqqYvAZICvjs', 'IZEXUFLARCUMynmHNBGo', 'PlbkrSYoHuZBWfYjYnfw', 'gVRrcxiDQubJiljoTbGm'] else False, df['utm_source'].values)]

grouped = df.groupby(['hit_date', 'is_social_networks']).agg(
    sum_target=('target', 'sum'),
    count_sessions=('session_id', 'count')
).reset_index()

cr_by_channel = grouped.groupby('is_social_networks').agg({
    'sum_target': 'sum',
    'count_sessions': 'sum'
}).reset_index()

cr_by_channel['cr'] = round(cr_by_channel['sum_target'] / cr_by_channel['count_sessions'] * 100, 2)
print("CR по каналам:")
print(cr_by_channel)

total_traffic = cr_by_channel['count_sessions'].sum()
total_conversions = cr_by_channel['sum_target'].sum()

# Доля трафика из соцсетей
traffic_share_social = (cr_by_channel.loc[cr_by_channel['is_social_networks'] == True, 'count_sessions'].values[0] / total_traffic) * 100

# Доля целевых действий из соцсетей
conversion_share_social = (cr_by_channel.loc[cr_by_channel['is_social_networks'] == True, 'sum_target'].values[0] / total_conversions) * 100

print(f"Доля трафика из соцсетей: {traffic_share_social:.1f}%")
print(f"Доля целевых действий из соцсетей: {conversion_share_social:.1f}%")

«Показатели социальных ситей демонстрируют конверсию на уровне других каналов (0,68 % против 0,65 %), а доля целевых действий (7,9 %) соответствует доле трафика (7,7 %). На текущем этапе нет оснований для масштабного наращивания бюджета, но канал стабилен и требует поддержания».
