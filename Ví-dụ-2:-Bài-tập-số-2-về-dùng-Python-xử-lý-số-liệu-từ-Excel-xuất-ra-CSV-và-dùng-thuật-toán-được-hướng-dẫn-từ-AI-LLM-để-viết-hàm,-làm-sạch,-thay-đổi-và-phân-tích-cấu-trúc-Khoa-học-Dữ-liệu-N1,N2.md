<h2><b>0. Hàm load các thư viện số học, dữ liệu, mảng và biểu đồ</b></h2>


```python
import numpy as np
import pandas as pd
#pd.__version__
import seaborn as sns
from matplotlib import pyplot as plt

from statsmodels.tsa.api import ExponentialSmoothing, SimpleExpSmoothing, Holt
from sklearn.linear_model import LinearRegression

import warnings
warnings.filterwarnings('ignore')
```

<h2><b>1. Hàm load dữ liệu từ file CSV, định dạng số cột, dòng</b></h2>


```python
df = pd.read_csv(r"C:\Python311\workspaces\P6B55.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
pd.set_option("display.max_columns",60)
df.shape
df
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Date</th>
      <th>S1</th>
      <th>S2</th>
      <th>S3</th>
      <th>S4</th>
      <th>S5</th>
      <th>S6</th>
      <th>S7</th>
      <th>S8</th>
      <th>S9</th>
      <th>S10</th>
      <th>S11</th>
      <th>S12</th>
      <th>S13</th>
      <th>S14</th>
      <th>S15</th>
      <th>S16</th>
      <th>S17</th>
      <th>S18</th>
      <th>S19</th>
      <th>S20</th>
      <th>S21</th>
      <th>S22</th>
      <th>S23</th>
      <th>S24</th>
      <th>S25</th>
      <th>S26</th>
      <th>S27</th>
      <th>S28</th>
      <th>S29</th>
      <th>S30</th>
      <th>S31</th>
      <th>S32</th>
      <th>S33</th>
      <th>S34</th>
      <th>S35</th>
      <th>S36</th>
      <th>S37</th>
      <th>S38</th>
      <th>S39</th>
      <th>S40</th>
      <th>S41</th>
      <th>S42</th>
      <th>S43</th>
      <th>S44</th>
      <th>S45</th>
      <th>S46</th>
      <th>S47</th>
      <th>S48</th>
      <th>S49</th>
      <th>S50</th>
      <th>S51</th>
      <th>S52</th>
      <th>S53</th>
      <th>S54</th>
      <th>S55</th>
      <th>ST</th>
      <th>Link</th>
      <th>Type</th>
      <th>BD</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>28/9/2023</td>
      <td>103</td>
      <td>94</td>
      <td>113</td>
      <td>91</td>
      <td>107</td>
      <td>94</td>
      <td>88</td>
      <td>108</td>
      <td>108</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>94</td>
      <td>93</td>
      <td>94</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>102</td>
      <td>99</td>
      <td>94</td>
      <td>114</td>
      <td>116</td>
      <td>108</td>
      <td>100</td>
      <td>94</td>
      <td>92</td>
      <td>89</td>
      <td>110</td>
      <td>99</td>
      <td>103</td>
      <td>115</td>
      <td>111</td>
      <td>107</td>
      <td>102</td>
      <td>97</td>
      <td>86</td>
      <td>92</td>
      <td>94</td>
      <td>100</td>
      <td>114</td>
      <td>108</td>
      <td>111</td>
      <td>113</td>
      <td>100</td>
      <td>105</td>
      <td>108</td>
      <td>104</td>
      <td>111</td>
      <td>97</td>
      <td>115</td>
      <td>98</td>
      <td>109</td>
      <td>97</td>
      <td>100</td>
      <td>102.000000</td>
      <td>https://vietlott.vn/vi/choi/power-6-55/thong-k...</td>
      <td>P7B55</td>
      <td>01.08.2017</td>
    </tr>
    <tr>
      <th>1</th>
      <td>30/9/2023</td>
      <td>103</td>
      <td>94</td>
      <td>114</td>
      <td>92</td>
      <td>107</td>
      <td>94</td>
      <td>88</td>
      <td>108</td>
      <td>108</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>95</td>
      <td>94</td>
      <td>94</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>100</td>
      <td>94</td>
      <td>114</td>
      <td>117</td>
      <td>109</td>
      <td>100</td>
      <td>94</td>
      <td>93</td>
      <td>89</td>
      <td>110</td>
      <td>100</td>
      <td>103</td>
      <td>115</td>
      <td>111</td>
      <td>107</td>
      <td>102</td>
      <td>98</td>
      <td>86</td>
      <td>93</td>
      <td>94</td>
      <td>100</td>
      <td>115</td>
      <td>108</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>105</td>
      <td>109</td>
      <td>104</td>
      <td>111</td>
      <td>98</td>
      <td>115</td>
      <td>98</td>
      <td>109</td>
      <td>97</td>
      <td>100</td>
      <td>102.310000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3/10/2023</td>
      <td>103</td>
      <td>94</td>
      <td>115</td>
      <td>92</td>
      <td>107</td>
      <td>94</td>
      <td>88</td>
      <td>108</td>
      <td>108</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>95</td>
      <td>94</td>
      <td>95</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>100</td>
      <td>94</td>
      <td>114</td>
      <td>117</td>
      <td>109</td>
      <td>100</td>
      <td>94</td>
      <td>94</td>
      <td>89</td>
      <td>111</td>
      <td>100</td>
      <td>103</td>
      <td>115</td>
      <td>111</td>
      <td>107</td>
      <td>102</td>
      <td>98</td>
      <td>87</td>
      <td>93</td>
      <td>94</td>
      <td>100</td>
      <td>115</td>
      <td>108</td>
      <td>111</td>
      <td>115</td>
      <td>101</td>
      <td>105</td>
      <td>109</td>
      <td>105</td>
      <td>111</td>
      <td>98</td>
      <td>115</td>
      <td>98</td>
      <td>109</td>
      <td>97</td>
      <td>100</td>
      <td>102.440000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>3</th>
      <td>7/10/2023</td>
      <td>104</td>
      <td>94</td>
      <td>115</td>
      <td>92</td>
      <td>107</td>
      <td>94</td>
      <td>88</td>
      <td>108</td>
      <td>108</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>95</td>
      <td>94</td>
      <td>95</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>100</td>
      <td>95</td>
      <td>114</td>
      <td>117</td>
      <td>109</td>
      <td>100</td>
      <td>94</td>
      <td>94</td>
      <td>89</td>
      <td>111</td>
      <td>100</td>
      <td>103</td>
      <td>115</td>
      <td>112</td>
      <td>107</td>
      <td>102</td>
      <td>98</td>
      <td>87</td>
      <td>93</td>
      <td>94</td>
      <td>100</td>
      <td>115</td>
      <td>108</td>
      <td>111</td>
      <td>115</td>
      <td>101</td>
      <td>106</td>
      <td>110</td>
      <td>105</td>
      <td>111</td>
      <td>98</td>
      <td>115</td>
      <td>98</td>
      <td>110</td>
      <td>97</td>
      <td>100</td>
      <td>102.550000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>4</th>
      <td>10/10/2023</td>
      <td>104</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>107</td>
      <td>95</td>
      <td>88</td>
      <td>108</td>
      <td>108</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>96</td>
      <td>94</td>
      <td>95</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>100</td>
      <td>95</td>
      <td>114</td>
      <td>118</td>
      <td>109</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>89</td>
      <td>111</td>
      <td>100</td>
      <td>103</td>
      <td>115</td>
      <td>112</td>
      <td>107</td>
      <td>102</td>
      <td>99</td>
      <td>88</td>
      <td>93</td>
      <td>94</td>
      <td>101</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>116</td>
      <td>101</td>
      <td>107</td>
      <td>110</td>
      <td>105</td>
      <td>111</td>
      <td>98</td>
      <td>115</td>
      <td>99</td>
      <td>110</td>
      <td>97</td>
      <td>100</td>
      <td>102.760000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>5</th>
      <td>12/10/2023</td>
      <td>104</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>109</td>
      <td>109</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>96</td>
      <td>94</td>
      <td>95</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>101</td>
      <td>95</td>
      <td>114</td>
      <td>118</td>
      <td>109</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>89</td>
      <td>111</td>
      <td>100</td>
      <td>103</td>
      <td>115</td>
      <td>112</td>
      <td>107</td>
      <td>102</td>
      <td>100</td>
      <td>88</td>
      <td>93</td>
      <td>94</td>
      <td>101</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>116</td>
      <td>101</td>
      <td>107</td>
      <td>110</td>
      <td>105</td>
      <td>111</td>
      <td>99</td>
      <td>115</td>
      <td>99</td>
      <td>110</td>
      <td>97</td>
      <td>100</td>
      <td>102.870000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>6</th>
      <td>14/10/2023</td>
      <td>104</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>96</td>
      <td>94</td>
      <td>95</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>101</td>
      <td>95</td>
      <td>114</td>
      <td>119</td>
      <td>109</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>89</td>
      <td>111</td>
      <td>101</td>
      <td>103</td>
      <td>115</td>
      <td>112</td>
      <td>108</td>
      <td>102</td>
      <td>100</td>
      <td>88</td>
      <td>94</td>
      <td>94</td>
      <td>101</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>116</td>
      <td>101</td>
      <td>107</td>
      <td>111</td>
      <td>105</td>
      <td>111</td>
      <td>99</td>
      <td>115</td>
      <td>99</td>
      <td>110</td>
      <td>97</td>
      <td>100</td>
      <td>102.980000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>7</th>
      <td>17/10/2023</td>
      <td>104</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>97</td>
      <td>94</td>
      <td>95</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>101</td>
      <td>95</td>
      <td>115</td>
      <td>119</td>
      <td>109</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>89</td>
      <td>111</td>
      <td>101</td>
      <td>103</td>
      <td>115</td>
      <td>113</td>
      <td>108</td>
      <td>102</td>
      <td>100</td>
      <td>88</td>
      <td>94</td>
      <td>94</td>
      <td>101</td>
      <td>116</td>
      <td>108</td>
      <td>112</td>
      <td>116</td>
      <td>101</td>
      <td>108</td>
      <td>112</td>
      <td>105</td>
      <td>111</td>
      <td>99</td>
      <td>115</td>
      <td>99</td>
      <td>110</td>
      <td>97</td>
      <td>100</td>
      <td>103.090000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>8</th>
      <td>19/10/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>94</td>
      <td>113</td>
      <td>110</td>
      <td>97</td>
      <td>94</td>
      <td>95</td>
      <td>90</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>101</td>
      <td>95</td>
      <td>115</td>
      <td>120</td>
      <td>109</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>89</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>115</td>
      <td>113</td>
      <td>108</td>
      <td>102</td>
      <td>100</td>
      <td>89</td>
      <td>94</td>
      <td>94</td>
      <td>101</td>
      <td>116</td>
      <td>108</td>
      <td>112</td>
      <td>116</td>
      <td>101</td>
      <td>108</td>
      <td>112</td>
      <td>105</td>
      <td>111</td>
      <td>99</td>
      <td>116</td>
      <td>99</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>9</th>
      <td>21/10/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>94</td>
      <td>114</td>
      <td>110</td>
      <td>97</td>
      <td>94</td>
      <td>95</td>
      <td>91</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>101</td>
      <td>95</td>
      <td>115</td>
      <td>120</td>
      <td>110</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>89</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>115</td>
      <td>113</td>
      <td>109</td>
      <td>102</td>
      <td>100</td>
      <td>89</td>
      <td>94</td>
      <td>94</td>
      <td>101</td>
      <td>116</td>
      <td>108</td>
      <td>112</td>
      <td>116</td>
      <td>101</td>
      <td>108</td>
      <td>113</td>
      <td>105</td>
      <td>111</td>
      <td>99</td>
      <td>116</td>
      <td>100</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.310000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>10</th>
      <td>24/10/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>94</td>
      <td>114</td>
      <td>111</td>
      <td>97</td>
      <td>94</td>
      <td>95</td>
      <td>91</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>102</td>
      <td>95</td>
      <td>115</td>
      <td>120</td>
      <td>110</td>
      <td>100</td>
      <td>96</td>
      <td>94</td>
      <td>89</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>115</td>
      <td>114</td>
      <td>109</td>
      <td>102</td>
      <td>100</td>
      <td>89</td>
      <td>94</td>
      <td>94</td>
      <td>102</td>
      <td>116</td>
      <td>108</td>
      <td>112</td>
      <td>117</td>
      <td>101</td>
      <td>108</td>
      <td>113</td>
      <td>105</td>
      <td>111</td>
      <td>99</td>
      <td>116</td>
      <td>100</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.420000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>11</th>
      <td>26/10/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>94</td>
      <td>114</td>
      <td>111</td>
      <td>97</td>
      <td>95</td>
      <td>95</td>
      <td>91</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>102</td>
      <td>95</td>
      <td>116</td>
      <td>120</td>
      <td>110</td>
      <td>100</td>
      <td>96</td>
      <td>94</td>
      <td>89</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>109</td>
      <td>102</td>
      <td>100</td>
      <td>90</td>
      <td>94</td>
      <td>94</td>
      <td>102</td>
      <td>116</td>
      <td>109</td>
      <td>113</td>
      <td>117</td>
      <td>101</td>
      <td>108</td>
      <td>113</td>
      <td>106</td>
      <td>111</td>
      <td>99</td>
      <td>116</td>
      <td>100</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.550000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>12</th>
      <td>28/10/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>95</td>
      <td>115</td>
      <td>111</td>
      <td>97</td>
      <td>96</td>
      <td>95</td>
      <td>91</td>
      <td>94</td>
      <td>108</td>
      <td>103</td>
      <td>102</td>
      <td>95</td>
      <td>116</td>
      <td>120</td>
      <td>110</td>
      <td>101</td>
      <td>96</td>
      <td>94</td>
      <td>89</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>109</td>
      <td>102</td>
      <td>100</td>
      <td>90</td>
      <td>94</td>
      <td>94</td>
      <td>102</td>
      <td>116</td>
      <td>109</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>114</td>
      <td>106</td>
      <td>111</td>
      <td>99</td>
      <td>116</td>
      <td>100</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.670000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>13</th>
      <td>31/10/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>109</td>
      <td>95</td>
      <td>115</td>
      <td>111</td>
      <td>97</td>
      <td>96</td>
      <td>95</td>
      <td>92</td>
      <td>95</td>
      <td>108</td>
      <td>103</td>
      <td>102</td>
      <td>95</td>
      <td>116</td>
      <td>120</td>
      <td>110</td>
      <td>101</td>
      <td>96</td>
      <td>94</td>
      <td>90</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>109</td>
      <td>102</td>
      <td>100</td>
      <td>91</td>
      <td>94</td>
      <td>94</td>
      <td>102</td>
      <td>116</td>
      <td>109</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>114</td>
      <td>106</td>
      <td>111</td>
      <td>99</td>
      <td>116</td>
      <td>100</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.750000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>14</th>
      <td>2/11/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>110</td>
      <td>95</td>
      <td>115</td>
      <td>111</td>
      <td>97</td>
      <td>96</td>
      <td>96</td>
      <td>92</td>
      <td>96</td>
      <td>108</td>
      <td>103</td>
      <td>102</td>
      <td>96</td>
      <td>116</td>
      <td>120</td>
      <td>110</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>90</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>109</td>
      <td>102</td>
      <td>101</td>
      <td>91</td>
      <td>94</td>
      <td>94</td>
      <td>102</td>
      <td>116</td>
      <td>109</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>114</td>
      <td>106</td>
      <td>111</td>
      <td>99</td>
      <td>116</td>
      <td>100</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.850000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>15</th>
      <td>4/11/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>110</td>
      <td>95</td>
      <td>115</td>
      <td>111</td>
      <td>97</td>
      <td>97</td>
      <td>96</td>
      <td>92</td>
      <td>96</td>
      <td>108</td>
      <td>103</td>
      <td>102</td>
      <td>96</td>
      <td>116</td>
      <td>120</td>
      <td>110</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>90</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>109</td>
      <td>103</td>
      <td>101</td>
      <td>92</td>
      <td>94</td>
      <td>94</td>
      <td>102</td>
      <td>116</td>
      <td>109</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>107</td>
      <td>111</td>
      <td>100</td>
      <td>116</td>
      <td>100</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>103.960000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>16</th>
      <td>7/11/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>110</td>
      <td>110</td>
      <td>95</td>
      <td>115</td>
      <td>112</td>
      <td>97</td>
      <td>97</td>
      <td>96</td>
      <td>92</td>
      <td>96</td>
      <td>109</td>
      <td>103</td>
      <td>103</td>
      <td>96</td>
      <td>116</td>
      <td>120</td>
      <td>110</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>91</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>109</td>
      <td>104</td>
      <td>101</td>
      <td>92</td>
      <td>94</td>
      <td>94</td>
      <td>102</td>
      <td>116</td>
      <td>109</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>107</td>
      <td>111</td>
      <td>100</td>
      <td>116</td>
      <td>101</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>104.070000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>17</th>
      <td>9/11/2023</td>
      <td>105</td>
      <td>94</td>
      <td>115</td>
      <td>93</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>111</td>
      <td>110</td>
      <td>95</td>
      <td>115</td>
      <td>112</td>
      <td>97</td>
      <td>97</td>
      <td>96</td>
      <td>92</td>
      <td>97</td>
      <td>109</td>
      <td>103</td>
      <td>103</td>
      <td>96</td>
      <td>116</td>
      <td>120</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>91</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>92</td>
      <td>94</td>
      <td>95</td>
      <td>102</td>
      <td>116</td>
      <td>109</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>111</td>
      <td>100</td>
      <td>116</td>
      <td>101</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>104.180000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>18</th>
      <td>11/11/2023</td>
      <td>105</td>
      <td>95</td>
      <td>116</td>
      <td>94</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>111</td>
      <td>110</td>
      <td>95</td>
      <td>115</td>
      <td>112</td>
      <td>97</td>
      <td>97</td>
      <td>96</td>
      <td>92</td>
      <td>97</td>
      <td>109</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>116</td>
      <td>120</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>91</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>92</td>
      <td>94</td>
      <td>95</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>111</td>
      <td>100</td>
      <td>116</td>
      <td>101</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>104.290000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>19</th>
      <td>14/11/2023</td>
      <td>105</td>
      <td>95</td>
      <td>116</td>
      <td>95</td>
      <td>108</td>
      <td>95</td>
      <td>88</td>
      <td>111</td>
      <td>111</td>
      <td>95</td>
      <td>115</td>
      <td>113</td>
      <td>97</td>
      <td>97</td>
      <td>97</td>
      <td>92</td>
      <td>97</td>
      <td>109</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>91</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>92</td>
      <td>95</td>
      <td>95</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>118</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>111</td>
      <td>100</td>
      <td>116</td>
      <td>101</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>104.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>20</th>
      <td>16/11/2023</td>
      <td>105</td>
      <td>95</td>
      <td>117</td>
      <td>95</td>
      <td>109</td>
      <td>95</td>
      <td>88</td>
      <td>111</td>
      <td>111</td>
      <td>96</td>
      <td>115</td>
      <td>113</td>
      <td>97</td>
      <td>97</td>
      <td>97</td>
      <td>92</td>
      <td>97</td>
      <td>110</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>91</td>
      <td>112</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>92</td>
      <td>95</td>
      <td>95</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>100</td>
      <td>116</td>
      <td>101</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>104.510000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>21</th>
      <td>18/11/2023</td>
      <td>106</td>
      <td>95</td>
      <td>117</td>
      <td>95</td>
      <td>109</td>
      <td>95</td>
      <td>89</td>
      <td>111</td>
      <td>111</td>
      <td>97</td>
      <td>115</td>
      <td>113</td>
      <td>97</td>
      <td>98</td>
      <td>97</td>
      <td>92</td>
      <td>97</td>
      <td>110</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>92</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>92</td>
      <td>95</td>
      <td>95</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>100</td>
      <td>116</td>
      <td>101</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>104.620000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>22</th>
      <td>21/11/2023</td>
      <td>106</td>
      <td>95</td>
      <td>118</td>
      <td>95</td>
      <td>109</td>
      <td>95</td>
      <td>90</td>
      <td>111</td>
      <td>111</td>
      <td>97</td>
      <td>115</td>
      <td>113</td>
      <td>97</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>97</td>
      <td>110</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>94</td>
      <td>92</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>114</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>93</td>
      <td>95</td>
      <td>96</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>100</td>
      <td>117</td>
      <td>101</td>
      <td>110</td>
      <td>97</td>
      <td>101</td>
      <td>104.730000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>23</th>
      <td>23/11/2023</td>
      <td>106</td>
      <td>95</td>
      <td>118</td>
      <td>96</td>
      <td>109</td>
      <td>96</td>
      <td>90</td>
      <td>111</td>
      <td>111</td>
      <td>97</td>
      <td>115</td>
      <td>113</td>
      <td>97</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>97</td>
      <td>110</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>101</td>
      <td>98</td>
      <td>94</td>
      <td>92</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>115</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>93</td>
      <td>95</td>
      <td>96</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>100</td>
      <td>117</td>
      <td>102</td>
      <td>110</td>
      <td>97</td>
      <td>102</td>
      <td>104.840000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>24</th>
      <td>25/11/2023</td>
      <td>106</td>
      <td>95</td>
      <td>118</td>
      <td>96</td>
      <td>109</td>
      <td>96</td>
      <td>91</td>
      <td>111</td>
      <td>112</td>
      <td>98</td>
      <td>115</td>
      <td>113</td>
      <td>97</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>98</td>
      <td>110</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>102</td>
      <td>98</td>
      <td>94</td>
      <td>92</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>115</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>93</td>
      <td>95</td>
      <td>96</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>115</td>
      <td>108</td>
      <td>112</td>
      <td>100</td>
      <td>117</td>
      <td>102</td>
      <td>111</td>
      <td>97</td>
      <td>102</td>
      <td>104.950000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>25</th>
      <td>28/11/2023</td>
      <td>106</td>
      <td>95</td>
      <td>118</td>
      <td>96</td>
      <td>109</td>
      <td>96</td>
      <td>91</td>
      <td>111</td>
      <td>112</td>
      <td>99</td>
      <td>115</td>
      <td>113</td>
      <td>97</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>98</td>
      <td>110</td>
      <td>104</td>
      <td>103</td>
      <td>96</td>
      <td>117</td>
      <td>120</td>
      <td>112</td>
      <td>102</td>
      <td>98</td>
      <td>94</td>
      <td>92</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>115</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>93</td>
      <td>95</td>
      <td>96</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>116</td>
      <td>109</td>
      <td>112</td>
      <td>100</td>
      <td>117</td>
      <td>103</td>
      <td>111</td>
      <td>97</td>
      <td>103</td>
      <td>105.050000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>26</th>
      <td>30/11/2023</td>
      <td>106</td>
      <td>95</td>
      <td>118</td>
      <td>96</td>
      <td>109</td>
      <td>96</td>
      <td>91</td>
      <td>111</td>
      <td>113</td>
      <td>99</td>
      <td>115</td>
      <td>113</td>
      <td>98</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>98</td>
      <td>110</td>
      <td>104</td>
      <td>103</td>
      <td>97</td>
      <td>117</td>
      <td>120</td>
      <td>112</td>
      <td>102</td>
      <td>98</td>
      <td>94</td>
      <td>93</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>115</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>93</td>
      <td>95</td>
      <td>96</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>116</td>
      <td>109</td>
      <td>112</td>
      <td>101</td>
      <td>117</td>
      <td>103</td>
      <td>111</td>
      <td>98</td>
      <td>103</td>
      <td>105.160000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>27</th>
      <td>2/12/2023</td>
      <td>107</td>
      <td>95</td>
      <td>118</td>
      <td>96</td>
      <td>109</td>
      <td>96</td>
      <td>91</td>
      <td>111</td>
      <td>113</td>
      <td>100</td>
      <td>115</td>
      <td>113</td>
      <td>98</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>98</td>
      <td>110</td>
      <td>104</td>
      <td>104</td>
      <td>97</td>
      <td>117</td>
      <td>120</td>
      <td>112</td>
      <td>102</td>
      <td>98</td>
      <td>94</td>
      <td>93</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>116</td>
      <td>115</td>
      <td>110</td>
      <td>104</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>96</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>116</td>
      <td>110</td>
      <td>112</td>
      <td>101</td>
      <td>118</td>
      <td>103</td>
      <td>111</td>
      <td>98</td>
      <td>103</td>
      <td>105.270000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>28</th>
      <td>5/12/2023</td>
      <td>107</td>
      <td>96</td>
      <td>118</td>
      <td>97</td>
      <td>109</td>
      <td>96</td>
      <td>91</td>
      <td>111</td>
      <td>113</td>
      <td>100</td>
      <td>115</td>
      <td>113</td>
      <td>98</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>98</td>
      <td>110</td>
      <td>105</td>
      <td>104</td>
      <td>97</td>
      <td>117</td>
      <td>120</td>
      <td>112</td>
      <td>102</td>
      <td>98</td>
      <td>94</td>
      <td>93</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>117</td>
      <td>115</td>
      <td>110</td>
      <td>105</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>97</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>116</td>
      <td>110</td>
      <td>113</td>
      <td>101</td>
      <td>118</td>
      <td>103</td>
      <td>111</td>
      <td>98</td>
      <td>103</td>
      <td>105.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>29</th>
      <td>7/12/2023</td>
      <td>107</td>
      <td>96</td>
      <td>118</td>
      <td>97</td>
      <td>109</td>
      <td>96</td>
      <td>91</td>
      <td>111</td>
      <td>114</td>
      <td>100</td>
      <td>115</td>
      <td>113</td>
      <td>99</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>98</td>
      <td>110</td>
      <td>105</td>
      <td>104</td>
      <td>97</td>
      <td>117</td>
      <td>120</td>
      <td>112</td>
      <td>102</td>
      <td>98</td>
      <td>94</td>
      <td>94</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>110</td>
      <td>105</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>97</td>
      <td>102</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>117</td>
      <td>110</td>
      <td>113</td>
      <td>102</td>
      <td>118</td>
      <td>103</td>
      <td>112</td>
      <td>98</td>
      <td>103</td>
      <td>105.530000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>30</th>
      <td>9/12/2023</td>
      <td>107</td>
      <td>96</td>
      <td>118</td>
      <td>97</td>
      <td>109</td>
      <td>97</td>
      <td>91</td>
      <td>111</td>
      <td>115</td>
      <td>100</td>
      <td>115</td>
      <td>113</td>
      <td>99</td>
      <td>98</td>
      <td>97</td>
      <td>93</td>
      <td>98</td>
      <td>110</td>
      <td>105</td>
      <td>104</td>
      <td>97</td>
      <td>117</td>
      <td>120</td>
      <td>112</td>
      <td>102</td>
      <td>99</td>
      <td>95</td>
      <td>94</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>111</td>
      <td>105</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>97</td>
      <td>102</td>
      <td>118</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>118</td>
      <td>110</td>
      <td>113</td>
      <td>102</td>
      <td>118</td>
      <td>103</td>
      <td>112</td>
      <td>98</td>
      <td>103</td>
      <td>105.650000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>31</th>
      <td>12/12/2023</td>
      <td>107</td>
      <td>96</td>
      <td>118</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>115</td>
      <td>100</td>
      <td>115</td>
      <td>113</td>
      <td>99</td>
      <td>98</td>
      <td>97</td>
      <td>94</td>
      <td>98</td>
      <td>110</td>
      <td>105</td>
      <td>104</td>
      <td>98</td>
      <td>117</td>
      <td>120</td>
      <td>112</td>
      <td>102</td>
      <td>99</td>
      <td>95</td>
      <td>94</td>
      <td>113</td>
      <td>101</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>112</td>
      <td>105</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>97</td>
      <td>102</td>
      <td>118</td>
      <td>110</td>
      <td>113</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>118</td>
      <td>110</td>
      <td>113</td>
      <td>103</td>
      <td>118</td>
      <td>103</td>
      <td>112</td>
      <td>98</td>
      <td>103</td>
      <td>105.763636</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>32</th>
      <td>14/12/2023</td>
      <td>108</td>
      <td>96</td>
      <td>118</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>115</td>
      <td>100</td>
      <td>115</td>
      <td>114</td>
      <td>99</td>
      <td>98</td>
      <td>97</td>
      <td>94</td>
      <td>98</td>
      <td>110</td>
      <td>105</td>
      <td>104</td>
      <td>98</td>
      <td>117</td>
      <td>121</td>
      <td>112</td>
      <td>102</td>
      <td>99</td>
      <td>95</td>
      <td>94</td>
      <td>113</td>
      <td>102</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>112</td>
      <td>105</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>97</td>
      <td>102</td>
      <td>118</td>
      <td>110</td>
      <td>114</td>
      <td>119</td>
      <td>101</td>
      <td>109</td>
      <td>118</td>
      <td>111</td>
      <td>113</td>
      <td>103</td>
      <td>118</td>
      <td>104</td>
      <td>112</td>
      <td>98</td>
      <td>103</td>
      <td>105.890909</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>33</th>
      <td>16/12/2023</td>
      <td>108</td>
      <td>96</td>
      <td>118</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>115</td>
      <td>100</td>
      <td>115</td>
      <td>114</td>
      <td>100</td>
      <td>98</td>
      <td>98</td>
      <td>94</td>
      <td>98</td>
      <td>110</td>
      <td>105</td>
      <td>104</td>
      <td>99</td>
      <td>117</td>
      <td>121</td>
      <td>112</td>
      <td>102</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>113</td>
      <td>102</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>113</td>
      <td>106</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>97</td>
      <td>102</td>
      <td>118</td>
      <td>110</td>
      <td>114</td>
      <td>119</td>
      <td>102</td>
      <td>109</td>
      <td>118</td>
      <td>111</td>
      <td>113</td>
      <td>103</td>
      <td>118</td>
      <td>104</td>
      <td>112</td>
      <td>98</td>
      <td>103</td>
      <td>106.020000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>34</th>
      <td>19/12/2023</td>
      <td>108</td>
      <td>96</td>
      <td>118</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>115</td>
      <td>100</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>99</td>
      <td>99</td>
      <td>94</td>
      <td>98</td>
      <td>111</td>
      <td>105</td>
      <td>104</td>
      <td>99</td>
      <td>117</td>
      <td>121</td>
      <td>113</td>
      <td>102</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>113</td>
      <td>102</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>114</td>
      <td>106</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>97</td>
      <td>102</td>
      <td>118</td>
      <td>110</td>
      <td>114</td>
      <td>119</td>
      <td>102</td>
      <td>109</td>
      <td>118</td>
      <td>111</td>
      <td>113</td>
      <td>103</td>
      <td>118</td>
      <td>104</td>
      <td>113</td>
      <td>98</td>
      <td>103</td>
      <td>106.145454</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>35</th>
      <td>21/12/2023</td>
      <td>108</td>
      <td>96</td>
      <td>119</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>116</td>
      <td>100</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>99</td>
      <td>99</td>
      <td>94</td>
      <td>98</td>
      <td>111</td>
      <td>105</td>
      <td>104</td>
      <td>99</td>
      <td>117</td>
      <td>121</td>
      <td>113</td>
      <td>102</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>113</td>
      <td>102</td>
      <td>104</td>
      <td>117</td>
      <td>116</td>
      <td>114</td>
      <td>106</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>98</td>
      <td>102</td>
      <td>119</td>
      <td>110</td>
      <td>114</td>
      <td>119</td>
      <td>102</td>
      <td>109</td>
      <td>119</td>
      <td>112</td>
      <td>113</td>
      <td>103</td>
      <td>118</td>
      <td>104</td>
      <td>113</td>
      <td>98</td>
      <td>103</td>
      <td>106.272727</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>36</th>
      <td>23/12/2023</td>
      <td>108</td>
      <td>96</td>
      <td>119</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>116</td>
      <td>100</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>99</td>
      <td>99</td>
      <td>94</td>
      <td>98</td>
      <td>111</td>
      <td>105</td>
      <td>104</td>
      <td>99</td>
      <td>118</td>
      <td>121</td>
      <td>113</td>
      <td>102</td>
      <td>100</td>
      <td>95</td>
      <td>94</td>
      <td>113</td>
      <td>102</td>
      <td>104</td>
      <td>118</td>
      <td>116</td>
      <td>114</td>
      <td>106</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>99</td>
      <td>102</td>
      <td>119</td>
      <td>110</td>
      <td>115</td>
      <td>119</td>
      <td>102</td>
      <td>110</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>103</td>
      <td>118</td>
      <td>104</td>
      <td>113</td>
      <td>98</td>
      <td>103</td>
      <td>106.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>37</th>
      <td>26/12/2023</td>
      <td>108</td>
      <td>96</td>
      <td>119</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>116</td>
      <td>101</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>99</td>
      <td>94</td>
      <td>99</td>
      <td>111</td>
      <td>105</td>
      <td>104</td>
      <td>99</td>
      <td>118</td>
      <td>121</td>
      <td>113</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>94</td>
      <td>114</td>
      <td>102</td>
      <td>104</td>
      <td>118</td>
      <td>116</td>
      <td>114</td>
      <td>106</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>99</td>
      <td>103</td>
      <td>119</td>
      <td>110</td>
      <td>115</td>
      <td>119</td>
      <td>102</td>
      <td>110</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>103</td>
      <td>118</td>
      <td>104</td>
      <td>113</td>
      <td>98</td>
      <td>103</td>
      <td>106.527273</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>38</th>
      <td>28/12/2023</td>
      <td>108</td>
      <td>96</td>
      <td>119</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>116</td>
      <td>101</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>99</td>
      <td>94</td>
      <td>99</td>
      <td>111</td>
      <td>105</td>
      <td>105</td>
      <td>99</td>
      <td>118</td>
      <td>121</td>
      <td>113</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>95</td>
      <td>114</td>
      <td>103</td>
      <td>104</td>
      <td>119</td>
      <td>116</td>
      <td>114</td>
      <td>106</td>
      <td>101</td>
      <td>94</td>
      <td>95</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>115</td>
      <td>119</td>
      <td>103</td>
      <td>110</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>103</td>
      <td>118</td>
      <td>105</td>
      <td>113</td>
      <td>98</td>
      <td>103</td>
      <td>106.654545</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>39</th>
      <td>30/12/2023</td>
      <td>108</td>
      <td>97</td>
      <td>119</td>
      <td>97</td>
      <td>109</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>117</td>
      <td>101</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>99</td>
      <td>94</td>
      <td>100</td>
      <td>111</td>
      <td>105</td>
      <td>105</td>
      <td>99</td>
      <td>118</td>
      <td>121</td>
      <td>113</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>95</td>
      <td>115</td>
      <td>103</td>
      <td>104</td>
      <td>120</td>
      <td>116</td>
      <td>114</td>
      <td>106</td>
      <td>101</td>
      <td>94</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>115</td>
      <td>119</td>
      <td>103</td>
      <td>110</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>103</td>
      <td>118</td>
      <td>106</td>
      <td>113</td>
      <td>98</td>
      <td>103</td>
      <td>106.780000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>40</th>
      <td>2/1/2024</td>
      <td>108</td>
      <td>98</td>
      <td>119</td>
      <td>97</td>
      <td>110</td>
      <td>98</td>
      <td>92</td>
      <td>111</td>
      <td>117</td>
      <td>101</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>99</td>
      <td>94</td>
      <td>100</td>
      <td>112</td>
      <td>105</td>
      <td>106</td>
      <td>99</td>
      <td>118</td>
      <td>121</td>
      <td>113</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>95</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>120</td>
      <td>116</td>
      <td>114</td>
      <td>106</td>
      <td>101</td>
      <td>95</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>115</td>
      <td>119</td>
      <td>104</td>
      <td>110</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>103</td>
      <td>118</td>
      <td>106</td>
      <td>113</td>
      <td>98</td>
      <td>103</td>
      <td>106.909091</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>41</th>
      <td>4/1/2024</td>
      <td>108</td>
      <td>98</td>
      <td>119</td>
      <td>97</td>
      <td>110</td>
      <td>98</td>
      <td>93</td>
      <td>111</td>
      <td>117</td>
      <td>101</td>
      <td>116</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>99</td>
      <td>94</td>
      <td>100</td>
      <td>112</td>
      <td>105</td>
      <td>106</td>
      <td>99</td>
      <td>118</td>
      <td>121</td>
      <td>113</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>96</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>120</td>
      <td>116</td>
      <td>115</td>
      <td>106</td>
      <td>101</td>
      <td>96</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>116</td>
      <td>119</td>
      <td>104</td>
      <td>110</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>103</td>
      <td>118</td>
      <td>107</td>
      <td>113</td>
      <td>99</td>
      <td>103</td>
      <td>107.036364</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>42</th>
      <td>6/1/2024</td>
      <td>108</td>
      <td>98</td>
      <td>119</td>
      <td>97</td>
      <td>110</td>
      <td>98</td>
      <td>93</td>
      <td>111</td>
      <td>117</td>
      <td>101</td>
      <td>117</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>100</td>
      <td>94</td>
      <td>101</td>
      <td>112</td>
      <td>105</td>
      <td>106</td>
      <td>100</td>
      <td>118</td>
      <td>121</td>
      <td>114</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>96</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>120</td>
      <td>116</td>
      <td>116</td>
      <td>106</td>
      <td>101</td>
      <td>96</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>116</td>
      <td>119</td>
      <td>104</td>
      <td>111</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>103</td>
      <td>118</td>
      <td>107</td>
      <td>113</td>
      <td>99</td>
      <td>103</td>
      <td>107.160000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>43</th>
      <td>9/1/2024</td>
      <td>108</td>
      <td>98</td>
      <td>119</td>
      <td>97</td>
      <td>110</td>
      <td>98</td>
      <td>93</td>
      <td>111</td>
      <td>117</td>
      <td>101</td>
      <td>117</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>100</td>
      <td>95</td>
      <td>101</td>
      <td>112</td>
      <td>105</td>
      <td>106</td>
      <td>100</td>
      <td>118</td>
      <td>121</td>
      <td>114</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>96</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>121</td>
      <td>116</td>
      <td>116</td>
      <td>106</td>
      <td>101</td>
      <td>96</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>116</td>
      <td>119</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>104</td>
      <td>118</td>
      <td>108</td>
      <td>114</td>
      <td>100</td>
      <td>103</td>
      <td>107.290909</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>44</th>
      <td>11/1/2024</td>
      <td>108</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>110</td>
      <td>98</td>
      <td>93</td>
      <td>111</td>
      <td>117</td>
      <td>101</td>
      <td>117</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>100</td>
      <td>95</td>
      <td>101</td>
      <td>112</td>
      <td>105</td>
      <td>106</td>
      <td>100</td>
      <td>118</td>
      <td>122</td>
      <td>114</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>97</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>122</td>
      <td>116</td>
      <td>116</td>
      <td>106</td>
      <td>101</td>
      <td>96</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>116</td>
      <td>120</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>104</td>
      <td>119</td>
      <td>109</td>
      <td>114</td>
      <td>100</td>
      <td>103</td>
      <td>107.420000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>45</th>
      <td>13/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>111</td>
      <td>98</td>
      <td>94</td>
      <td>111</td>
      <td>117</td>
      <td>101</td>
      <td>117</td>
      <td>114</td>
      <td>100</td>
      <td>100</td>
      <td>100</td>
      <td>95</td>
      <td>101</td>
      <td>112</td>
      <td>105</td>
      <td>106</td>
      <td>101</td>
      <td>118</td>
      <td>123</td>
      <td>114</td>
      <td>103</td>
      <td>100</td>
      <td>96</td>
      <td>97</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>122</td>
      <td>116</td>
      <td>116</td>
      <td>107</td>
      <td>101</td>
      <td>96</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>111</td>
      <td>116</td>
      <td>120</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>104</td>
      <td>119</td>
      <td>109</td>
      <td>114</td>
      <td>100</td>
      <td>103</td>
      <td>107.550000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>46</th>
      <td>16/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>111</td>
      <td>98</td>
      <td>94</td>
      <td>111</td>
      <td>118</td>
      <td>101</td>
      <td>117</td>
      <td>114</td>
      <td>100</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>101</td>
      <td>113</td>
      <td>105</td>
      <td>107</td>
      <td>101</td>
      <td>118</td>
      <td>123</td>
      <td>114</td>
      <td>103</td>
      <td>100</td>
      <td>97</td>
      <td>97</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>122</td>
      <td>116</td>
      <td>116</td>
      <td>107</td>
      <td>101</td>
      <td>96</td>
      <td>96</td>
      <td>99</td>
      <td>104</td>
      <td>119</td>
      <td>112</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>104</td>
      <td>119</td>
      <td>109</td>
      <td>114</td>
      <td>100</td>
      <td>103</td>
      <td>107.670000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>47</th>
      <td>18/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>111</td>
      <td>98</td>
      <td>94</td>
      <td>111</td>
      <td>118</td>
      <td>101</td>
      <td>117</td>
      <td>115</td>
      <td>100</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>101</td>
      <td>113</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>118</td>
      <td>123</td>
      <td>114</td>
      <td>103</td>
      <td>100</td>
      <td>97</td>
      <td>97</td>
      <td>115</td>
      <td>103</td>
      <td>105</td>
      <td>122</td>
      <td>117</td>
      <td>116</td>
      <td>108</td>
      <td>101</td>
      <td>96</td>
      <td>97</td>
      <td>99</td>
      <td>105</td>
      <td>119</td>
      <td>112</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>113</td>
      <td>114</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>114</td>
      <td>100</td>
      <td>103</td>
      <td>107.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>48</th>
      <td>20/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>111</td>
      <td>99</td>
      <td>94</td>
      <td>111</td>
      <td>118</td>
      <td>101</td>
      <td>117</td>
      <td>115</td>
      <td>100</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>101</td>
      <td>113</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>118</td>
      <td>123</td>
      <td>114</td>
      <td>104</td>
      <td>100</td>
      <td>97</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>122</td>
      <td>117</td>
      <td>117</td>
      <td>108</td>
      <td>101</td>
      <td>96</td>
      <td>98</td>
      <td>99</td>
      <td>105</td>
      <td>119</td>
      <td>112</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>113</td>
      <td>115</td>
      <td>104</td>
      <td>119</td>
      <td>110</td>
      <td>114</td>
      <td>101</td>
      <td>103</td>
      <td>107.927273</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>49</th>
      <td>23/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>111</td>
      <td>99</td>
      <td>94</td>
      <td>111</td>
      <td>118</td>
      <td>101</td>
      <td>117</td>
      <td>115</td>
      <td>101</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>101</td>
      <td>113</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>118</td>
      <td>124</td>
      <td>114</td>
      <td>104</td>
      <td>100</td>
      <td>98</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>123</td>
      <td>117</td>
      <td>117</td>
      <td>108</td>
      <td>101</td>
      <td>96</td>
      <td>98</td>
      <td>99</td>
      <td>105</td>
      <td>119</td>
      <td>112</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>114</td>
      <td>116</td>
      <td>104</td>
      <td>120</td>
      <td>110</td>
      <td>114</td>
      <td>101</td>
      <td>103</td>
      <td>108.054546</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>50</th>
      <td>25/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>111</td>
      <td>99</td>
      <td>94</td>
      <td>111</td>
      <td>118</td>
      <td>101</td>
      <td>117</td>
      <td>115</td>
      <td>102</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>102</td>
      <td>113</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>118</td>
      <td>124</td>
      <td>114</td>
      <td>104</td>
      <td>100</td>
      <td>98</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>123</td>
      <td>117</td>
      <td>117</td>
      <td>109</td>
      <td>101</td>
      <td>96</td>
      <td>99</td>
      <td>99</td>
      <td>105</td>
      <td>119</td>
      <td>113</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>111</td>
      <td>119</td>
      <td>115</td>
      <td>116</td>
      <td>104</td>
      <td>120</td>
      <td>110</td>
      <td>114</td>
      <td>101</td>
      <td>103</td>
      <td>108.160000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>51</th>
      <td>27/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>119</td>
      <td>97</td>
      <td>111</td>
      <td>100</td>
      <td>94</td>
      <td>111</td>
      <td>118</td>
      <td>101</td>
      <td>117</td>
      <td>116</td>
      <td>103</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>102</td>
      <td>113</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>118</td>
      <td>124</td>
      <td>114</td>
      <td>104</td>
      <td>100</td>
      <td>98</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>123</td>
      <td>117</td>
      <td>117</td>
      <td>109</td>
      <td>101</td>
      <td>96</td>
      <td>100</td>
      <td>99</td>
      <td>105</td>
      <td>120</td>
      <td>113</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>112</td>
      <td>119</td>
      <td>115</td>
      <td>116</td>
      <td>104</td>
      <td>120</td>
      <td>110</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>108.290000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>52</th>
      <td>30/1/2024</td>
      <td>109</td>
      <td>99</td>
      <td>120</td>
      <td>97</td>
      <td>111</td>
      <td>100</td>
      <td>94</td>
      <td>111</td>
      <td>119</td>
      <td>102</td>
      <td>117</td>
      <td>116</td>
      <td>104</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>102</td>
      <td>113</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>118</td>
      <td>124</td>
      <td>114</td>
      <td>104</td>
      <td>100</td>
      <td>98</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>123</td>
      <td>117</td>
      <td>117</td>
      <td>109</td>
      <td>101</td>
      <td>96</td>
      <td>100</td>
      <td>99</td>
      <td>106</td>
      <td>120</td>
      <td>113</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>112</td>
      <td>119</td>
      <td>115</td>
      <td>117</td>
      <td>104</td>
      <td>120</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>108.420000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>53</th>
      <td>1/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>120</td>
      <td>97</td>
      <td>111</td>
      <td>100</td>
      <td>95</td>
      <td>111</td>
      <td>119</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>104</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>102</td>
      <td>113</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>119</td>
      <td>124</td>
      <td>114</td>
      <td>104</td>
      <td>100</td>
      <td>98</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>124</td>
      <td>117</td>
      <td>117</td>
      <td>109</td>
      <td>101</td>
      <td>96</td>
      <td>100</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>113</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>112</td>
      <td>119</td>
      <td>115</td>
      <td>117</td>
      <td>104</td>
      <td>120</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>108.550000</td>
      <td>1.015799708</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>54</th>
      <td>3/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>120</td>
      <td>98</td>
      <td>111</td>
      <td>101</td>
      <td>96</td>
      <td>111</td>
      <td>119</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>102</td>
      <td>114</td>
      <td>105</td>
      <td>108</td>
      <td>101</td>
      <td>119</td>
      <td>124</td>
      <td>114</td>
      <td>104</td>
      <td>101</td>
      <td>98</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>124</td>
      <td>117</td>
      <td>117</td>
      <td>109</td>
      <td>101</td>
      <td>96</td>
      <td>100</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>113</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>112</td>
      <td>119</td>
      <td>115</td>
      <td>118</td>
      <td>104</td>
      <td>120</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>108.670000</td>
      <td>1.037802307</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>55</th>
      <td>6/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>120</td>
      <td>98</td>
      <td>111</td>
      <td>101</td>
      <td>96</td>
      <td>112</td>
      <td>119</td>
      <td>103</td>
      <td>117</td>
      <td>116</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>102</td>
      <td>114</td>
      <td>106</td>
      <td>108</td>
      <td>101</td>
      <td>119</td>
      <td>124</td>
      <td>115</td>
      <td>104</td>
      <td>101</td>
      <td>99</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>105</td>
      <td>124</td>
      <td>117</td>
      <td>118</td>
      <td>109</td>
      <td>101</td>
      <td>96</td>
      <td>100</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>113</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>113</td>
      <td>119</td>
      <td>115</td>
      <td>118</td>
      <td>104</td>
      <td>121</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>108.800000</td>
      <td>0.971428571</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>56</th>
      <td>8/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>120</td>
      <td>98</td>
      <td>111</td>
      <td>101</td>
      <td>96</td>
      <td>112</td>
      <td>119</td>
      <td>103</td>
      <td>118</td>
      <td>116</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>102</td>
      <td>114</td>
      <td>106</td>
      <td>108</td>
      <td>101</td>
      <td>120</td>
      <td>124</td>
      <td>115</td>
      <td>104</td>
      <td>101</td>
      <td>99</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>106</td>
      <td>124</td>
      <td>117</td>
      <td>118</td>
      <td>110</td>
      <td>102</td>
      <td>96</td>
      <td>101</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>114</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>113</td>
      <td>119</td>
      <td>115</td>
      <td>118</td>
      <td>104</td>
      <td>121</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>108.930000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>57</th>
      <td>13/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>120</td>
      <td>98</td>
      <td>111</td>
      <td>101</td>
      <td>96</td>
      <td>113</td>
      <td>119</td>
      <td>103</td>
      <td>118</td>
      <td>116</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>103</td>
      <td>115</td>
      <td>106</td>
      <td>108</td>
      <td>101</td>
      <td>121</td>
      <td>124</td>
      <td>115</td>
      <td>104</td>
      <td>101</td>
      <td>99</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>107</td>
      <td>124</td>
      <td>117</td>
      <td>119</td>
      <td>110</td>
      <td>102</td>
      <td>96</td>
      <td>101</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>114</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>113</td>
      <td>119</td>
      <td>115</td>
      <td>119</td>
      <td>104</td>
      <td>121</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>109.050000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>58</th>
      <td>15/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>121</td>
      <td>98</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>114</td>
      <td>119</td>
      <td>103</td>
      <td>118</td>
      <td>116</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>103</td>
      <td>116</td>
      <td>107</td>
      <td>108</td>
      <td>102</td>
      <td>121</td>
      <td>124</td>
      <td>115</td>
      <td>104</td>
      <td>102</td>
      <td>99</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>107</td>
      <td>124</td>
      <td>117</td>
      <td>119</td>
      <td>110</td>
      <td>102</td>
      <td>96</td>
      <td>101</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>114</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>113</td>
      <td>119</td>
      <td>115</td>
      <td>119</td>
      <td>104</td>
      <td>121</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>104</td>
      <td>109.180000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>59</th>
      <td>17/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>121</td>
      <td>98</td>
      <td>111</td>
      <td>101</td>
      <td>97</td>
      <td>115</td>
      <td>119</td>
      <td>103</td>
      <td>118</td>
      <td>117</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>104</td>
      <td>116</td>
      <td>107</td>
      <td>108</td>
      <td>102</td>
      <td>121</td>
      <td>124</td>
      <td>115</td>
      <td>104</td>
      <td>102</td>
      <td>100</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>107</td>
      <td>124</td>
      <td>117</td>
      <td>119</td>
      <td>110</td>
      <td>102</td>
      <td>96</td>
      <td>102</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>114</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>113</td>
      <td>120</td>
      <td>115</td>
      <td>119</td>
      <td>104</td>
      <td>121</td>
      <td>111</td>
      <td>114</td>
      <td>101</td>
      <td>105</td>
      <td>109.310000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>60</th>
      <td>20/2/2024</td>
      <td>109</td>
      <td>100</td>
      <td>121</td>
      <td>98</td>
      <td>112</td>
      <td>101</td>
      <td>97</td>
      <td>115</td>
      <td>119</td>
      <td>103</td>
      <td>118</td>
      <td>117</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>104</td>
      <td>116</td>
      <td>107</td>
      <td>108</td>
      <td>102</td>
      <td>121</td>
      <td>124</td>
      <td>115</td>
      <td>104</td>
      <td>102</td>
      <td>100</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>107</td>
      <td>124</td>
      <td>117</td>
      <td>120</td>
      <td>110</td>
      <td>102</td>
      <td>96</td>
      <td>102</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>114</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>114</td>
      <td>120</td>
      <td>115</td>
      <td>119</td>
      <td>105</td>
      <td>122</td>
      <td>112</td>
      <td>114</td>
      <td>101</td>
      <td>106</td>
      <td>109.440000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>61</th>
      <td>22/2/2024</td>
      <td>110</td>
      <td>100</td>
      <td>121</td>
      <td>98</td>
      <td>112</td>
      <td>101</td>
      <td>97</td>
      <td>116</td>
      <td>119</td>
      <td>103</td>
      <td>118</td>
      <td>117</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>104</td>
      <td>116</td>
      <td>108</td>
      <td>108</td>
      <td>102</td>
      <td>121</td>
      <td>124</td>
      <td>116</td>
      <td>104</td>
      <td>102</td>
      <td>100</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>108</td>
      <td>124</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>102</td>
      <td>96</td>
      <td>102</td>
      <td>100</td>
      <td>107</td>
      <td>120</td>
      <td>114</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>114</td>
      <td>120</td>
      <td>115</td>
      <td>119</td>
      <td>105</td>
      <td>122</td>
      <td>112</td>
      <td>114</td>
      <td>101</td>
      <td>107</td>
      <td>109.560000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>62</th>
      <td>24/2/2024</td>
      <td>110</td>
      <td>100</td>
      <td>122</td>
      <td>98</td>
      <td>112</td>
      <td>101</td>
      <td>97</td>
      <td>116</td>
      <td>119</td>
      <td>103</td>
      <td>118</td>
      <td>117</td>
      <td>105</td>
      <td>101</td>
      <td>100</td>
      <td>95</td>
      <td>104</td>
      <td>116</td>
      <td>108</td>
      <td>108</td>
      <td>102</td>
      <td>122</td>
      <td>124</td>
      <td>116</td>
      <td>104</td>
      <td>103</td>
      <td>101</td>
      <td>97</td>
      <td>116</td>
      <td>103</td>
      <td>108</td>
      <td>124</td>
      <td>117</td>
      <td>120</td>
      <td>111</td>
      <td>102</td>
      <td>96</td>
      <td>103</td>
      <td>100</td>
      <td>108</td>
      <td>120</td>
      <td>114</td>
      <td>117</td>
      <td>120</td>
      <td>105</td>
      <td>114</td>
      <td>120</td>
      <td>115</td>
      <td>119</td>
      <td>105</td>
      <td>122</td>
      <td>112</td>
      <td>114</td>
      <td>101</td>
      <td>107</td>
      <td>109.670000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
</div>



<h2><b>2. Hàm định dạng lại đúng, kiểm tra kiểu Ngày/Tháng/Năm - dd/mm/yyyy</b></h2>


```python
# Chuyển đổi cột ngày tháng thành định dạng 'yyyy/mm/dd'

df['Date'] = pd.to_datetime(df['Date'], format='%d/%m/%Y')

# Hiển thị DataFrame đã chuyển đổi
print(f"Date range of gold from - {df.loc[:,'Date'][0]} to {df.loc[:,'Date'][len(df)-1]}")

# Tạo DatetimeIndex từ '9/28/2023' đến ngày cuối cùng trong DataFrame df
daterange = pd.date_range(start='24/09/2023', end=df.loc[:, 'Date'].iloc[-1], freq='D')
formatted_date = daterange.strftime('%d/%m/%Y')
# Thay thế ngày cuối cùng bằng ngày trong DataFrame df
print(formatted_date)
```

    Date range of gold from - 2023-09-28 00:00:00 to 2024-02-24 00:00:00
    Index(['24/09/2023', '25/09/2023', '26/09/2023', '27/09/2023', '28/09/2023',
           '29/09/2023', '30/09/2023', '01/10/2023', '02/10/2023', '03/10/2023',
           ...
           '15/02/2024', '16/02/2024', '17/02/2024', '18/02/2024', '19/02/2024',
           '20/02/2024', '21/02/2024', '22/02/2024', '23/02/2024', '24/02/2024'],
          dtype='object', length=154)
    

<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.1. Hàm chống trùng lặp dữ liệu</b>


```python
df = df.drop_duplicates()
df.shape
```




    (63, 60)



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.2. Hàm matplotlib.pyplot vẽ biểu đồ kiểm tra tính logic của dữ liệu</b>


```python
import pandas as pd
import matplotlib.pyplot as plt

# Đọc dữ liệu từ file csv
data = pd.read_csv(r"C:\Python311\workspaces\P6B55.csv")
# Thiết lập kích thước biểu đồ
plt.figure(figsize=(10, 6))

# Vẽ các đường line từ S01 đến S55
for column in data.columns[1:56]:
    plt.plot(data['Date'], data[column], label=column)

# Thiết lập tiêu đề và các trục
plt.title('Biểu đồ thống kê số lần')
plt.xlabel('Ngày')
plt.ylabel('Số lần')

# Xoay đứng trục ngày tháng
plt.xticks(rotation='vertical')

# Hiển thị grid
plt.grid(True)

# Hiển thị chú thích
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')

# Hiển thị biểu đồ
plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_9_0.png)
    


<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.3. Hàm describe() tính toán các chỉ số max, min, 25% tối thiểu, 50% trung bình, 75% hiệu suất để kiểm tra tính hợp lệ của dữ liệu</b>


```python
round(df.describe(),0)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Date</th>
      <th>S1</th>
      <th>S2</th>
      <th>S3</th>
      <th>S4</th>
      <th>S5</th>
      <th>S6</th>
      <th>S7</th>
      <th>S8</th>
      <th>S9</th>
      <th>S10</th>
      <th>S11</th>
      <th>S12</th>
      <th>S13</th>
      <th>S14</th>
      <th>S15</th>
      <th>S16</th>
      <th>S17</th>
      <th>S18</th>
      <th>S19</th>
      <th>S20</th>
      <th>S21</th>
      <th>S22</th>
      <th>S23</th>
      <th>S24</th>
      <th>S25</th>
      <th>S26</th>
      <th>S27</th>
      <th>S28</th>
      <th>S29</th>
      <th>S30</th>
      <th>S31</th>
      <th>S32</th>
      <th>S33</th>
      <th>S34</th>
      <th>S35</th>
      <th>S36</th>
      <th>S37</th>
      <th>S38</th>
      <th>S39</th>
      <th>S40</th>
      <th>S41</th>
      <th>S42</th>
      <th>S43</th>
      <th>S44</th>
      <th>S45</th>
      <th>S46</th>
      <th>S47</th>
      <th>S48</th>
      <th>S49</th>
      <th>S50</th>
      <th>S51</th>
      <th>S52</th>
      <th>S53</th>
      <th>S54</th>
      <th>S55</th>
      <th>ST</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>63</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>63.0</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>2023-12-11 18:40:00</td>
      <td>107.0</td>
      <td>96.0</td>
      <td>118.0</td>
      <td>96.0</td>
      <td>109.0</td>
      <td>97.0</td>
      <td>91.0</td>
      <td>111.0</td>
      <td>114.0</td>
      <td>99.0</td>
      <td>116.0</td>
      <td>113.0</td>
      <td>99.0</td>
      <td>98.0</td>
      <td>98.0</td>
      <td>93.0</td>
      <td>98.0</td>
      <td>111.0</td>
      <td>104.0</td>
      <td>104.0</td>
      <td>98.0</td>
      <td>117.0</td>
      <td>121.0</td>
      <td>112.0</td>
      <td>102.0</td>
      <td>98.0</td>
      <td>96.0</td>
      <td>93.0</td>
      <td>114.0</td>
      <td>102.0</td>
      <td>104.0</td>
      <td>119.0</td>
      <td>115.0</td>
      <td>113.0</td>
      <td>105.0</td>
      <td>101.0</td>
      <td>93.0</td>
      <td>96.0</td>
      <td>97.0</td>
      <td>103.0</td>
      <td>118.0</td>
      <td>110.0</td>
      <td>114.0</td>
      <td>119.0</td>
      <td>103.0</td>
      <td>110.0</td>
      <td>116.0</td>
      <td>110.0</td>
      <td>114.0</td>
      <td>102.0</td>
      <td>118.0</td>
      <td>104.0</td>
      <td>112.0</td>
      <td>98.0</td>
      <td>102.0</td>
      <td>106.0</td>
    </tr>
    <tr>
      <th>min</th>
      <td>2023-09-28 00:00:00</td>
      <td>103.0</td>
      <td>94.0</td>
      <td>113.0</td>
      <td>91.0</td>
      <td>107.0</td>
      <td>94.0</td>
      <td>88.0</td>
      <td>108.0</td>
      <td>108.0</td>
      <td>94.0</td>
      <td>113.0</td>
      <td>110.0</td>
      <td>94.0</td>
      <td>93.0</td>
      <td>94.0</td>
      <td>90.0</td>
      <td>94.0</td>
      <td>108.0</td>
      <td>102.0</td>
      <td>99.0</td>
      <td>94.0</td>
      <td>114.0</td>
      <td>116.0</td>
      <td>108.0</td>
      <td>100.0</td>
      <td>94.0</td>
      <td>92.0</td>
      <td>89.0</td>
      <td>110.0</td>
      <td>99.0</td>
      <td>103.0</td>
      <td>115.0</td>
      <td>111.0</td>
      <td>107.0</td>
      <td>102.0</td>
      <td>97.0</td>
      <td>86.0</td>
      <td>92.0</td>
      <td>94.0</td>
      <td>100.0</td>
      <td>114.0</td>
      <td>108.0</td>
      <td>111.0</td>
      <td>113.0</td>
      <td>100.0</td>
      <td>105.0</td>
      <td>108.0</td>
      <td>104.0</td>
      <td>111.0</td>
      <td>97.0</td>
      <td>115.0</td>
      <td>98.0</td>
      <td>109.0</td>
      <td>97.0</td>
      <td>100.0</td>
      <td>102.0</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>2023-11-05 12:00:00</td>
      <td>105.0</td>
      <td>94.0</td>
      <td>115.0</td>
      <td>93.0</td>
      <td>108.0</td>
      <td>95.0</td>
      <td>88.0</td>
      <td>110.0</td>
      <td>110.0</td>
      <td>95.0</td>
      <td>115.0</td>
      <td>112.0</td>
      <td>97.0</td>
      <td>97.0</td>
      <td>96.0</td>
      <td>92.0</td>
      <td>96.0</td>
      <td>108.0</td>
      <td>103.0</td>
      <td>102.0</td>
      <td>96.0</td>
      <td>116.0</td>
      <td>120.0</td>
      <td>110.0</td>
      <td>101.0</td>
      <td>97.0</td>
      <td>94.0</td>
      <td>90.0</td>
      <td>112.0</td>
      <td>101.0</td>
      <td>103.0</td>
      <td>116.0</td>
      <td>114.0</td>
      <td>109.0</td>
      <td>104.0</td>
      <td>101.0</td>
      <td>92.0</td>
      <td>94.0</td>
      <td>94.0</td>
      <td>102.0</td>
      <td>116.0</td>
      <td>109.0</td>
      <td>113.0</td>
      <td>118.0</td>
      <td>101.0</td>
      <td>109.0</td>
      <td>115.0</td>
      <td>107.0</td>
      <td>111.0</td>
      <td>100.0</td>
      <td>116.0</td>
      <td>100.0</td>
      <td>110.0</td>
      <td>97.0</td>
      <td>101.0</td>
      <td>104.0</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>2023-12-12 00:00:00</td>
      <td>107.0</td>
      <td>96.0</td>
      <td>118.0</td>
      <td>97.0</td>
      <td>109.0</td>
      <td>98.0</td>
      <td>92.0</td>
      <td>111.0</td>
      <td>115.0</td>
      <td>100.0</td>
      <td>115.0</td>
      <td>113.0</td>
      <td>99.0</td>
      <td>98.0</td>
      <td>97.0</td>
      <td>94.0</td>
      <td>98.0</td>
      <td>110.0</td>
      <td>105.0</td>
      <td>104.0</td>
      <td>98.0</td>
      <td>117.0</td>
      <td>120.0</td>
      <td>112.0</td>
      <td>102.0</td>
      <td>99.0</td>
      <td>95.0</td>
      <td>94.0</td>
      <td>113.0</td>
      <td>101.0</td>
      <td>103.0</td>
      <td>117.0</td>
      <td>116.0</td>
      <td>112.0</td>
      <td>105.0</td>
      <td>101.0</td>
      <td>94.0</td>
      <td>95.0</td>
      <td>97.0</td>
      <td>102.0</td>
      <td>118.0</td>
      <td>110.0</td>
      <td>113.0</td>
      <td>119.0</td>
      <td>101.0</td>
      <td>109.0</td>
      <td>118.0</td>
      <td>110.0</td>
      <td>113.0</td>
      <td>103.0</td>
      <td>118.0</td>
      <td>103.0</td>
      <td>112.0</td>
      <td>98.0</td>
      <td>103.0</td>
      <td>106.0</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>2024-01-17 00:00:00</td>
      <td>109.0</td>
      <td>99.0</td>
      <td>119.0</td>
      <td>97.0</td>
      <td>111.0</td>
      <td>98.0</td>
      <td>94.0</td>
      <td>111.0</td>
      <td>118.0</td>
      <td>101.0</td>
      <td>117.0</td>
      <td>114.0</td>
      <td>100.0</td>
      <td>101.0</td>
      <td>100.0</td>
      <td>95.0</td>
      <td>101.0</td>
      <td>113.0</td>
      <td>105.0</td>
      <td>108.0</td>
      <td>101.0</td>
      <td>118.0</td>
      <td>123.0</td>
      <td>114.0</td>
      <td>103.0</td>
      <td>100.0</td>
      <td>97.0</td>
      <td>97.0</td>
      <td>115.0</td>
      <td>103.0</td>
      <td>105.0</td>
      <td>122.0</td>
      <td>116.0</td>
      <td>116.0</td>
      <td>108.0</td>
      <td>101.0</td>
      <td>96.0</td>
      <td>96.0</td>
      <td>99.0</td>
      <td>104.0</td>
      <td>119.0</td>
      <td>112.0</td>
      <td>117.0</td>
      <td>120.0</td>
      <td>105.0</td>
      <td>111.0</td>
      <td>119.0</td>
      <td>113.0</td>
      <td>114.0</td>
      <td>104.0</td>
      <td>119.0</td>
      <td>110.0</td>
      <td>114.0</td>
      <td>100.0</td>
      <td>103.0</td>
      <td>108.0</td>
    </tr>
    <tr>
      <th>max</th>
      <td>2024-02-24 00:00:00</td>
      <td>110.0</td>
      <td>100.0</td>
      <td>122.0</td>
      <td>98.0</td>
      <td>112.0</td>
      <td>101.0</td>
      <td>97.0</td>
      <td>116.0</td>
      <td>119.0</td>
      <td>103.0</td>
      <td>118.0</td>
      <td>117.0</td>
      <td>105.0</td>
      <td>101.0</td>
      <td>100.0</td>
      <td>95.0</td>
      <td>104.0</td>
      <td>116.0</td>
      <td>108.0</td>
      <td>108.0</td>
      <td>102.0</td>
      <td>122.0</td>
      <td>124.0</td>
      <td>116.0</td>
      <td>104.0</td>
      <td>103.0</td>
      <td>101.0</td>
      <td>97.0</td>
      <td>116.0</td>
      <td>103.0</td>
      <td>108.0</td>
      <td>124.0</td>
      <td>117.0</td>
      <td>120.0</td>
      <td>111.0</td>
      <td>102.0</td>
      <td>96.0</td>
      <td>103.0</td>
      <td>100.0</td>
      <td>108.0</td>
      <td>120.0</td>
      <td>114.0</td>
      <td>117.0</td>
      <td>120.0</td>
      <td>105.0</td>
      <td>114.0</td>
      <td>120.0</td>
      <td>115.0</td>
      <td>119.0</td>
      <td>105.0</td>
      <td>122.0</td>
      <td>112.0</td>
      <td>114.0</td>
      <td>101.0</td>
      <td>107.0</td>
      <td>110.0</td>
    </tr>
    <tr>
      <th>std</th>
      <td>NaN</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>1.0</td>
      <td>2.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>4.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>3.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>1.0</td>
      <td>3.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>1.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>1.0</td>
      <td>1.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>4.0</td>
      <td>3.0</td>
      <td>1.0</td>
      <td>3.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>3.0</td>
      <td>4.0</td>
      <td>3.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>5.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
      <td>2.0</td>
    </tr>
  </tbody>
</table>
</div>



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.4. Hàm columns kiểm tra xác định tên Trường dữ liệu </b>


```python
df.columns
```




    Index(['Date', 'S1', 'S2', 'S3', 'S4', 'S5', 'S6', 'S7', 'S8', 'S9', 'S10',
           'S11', 'S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19', 'S20',
           'S21', 'S22', 'S23', 'S24', 'S25', 'S26', 'S27', 'S28', 'S29', 'S30',
           'S31', 'S32', 'S33', 'S34', 'S35', 'S36', 'S37', 'S38', 'S39', 'S40',
           'S41', 'S42', 'S43', 'S44', 'S45', 'S46', 'S47', 'S48', 'S49', 'S50',
           'S51', 'S52', 'S53', 'S54', 'S55', 'ST', 'Link', 'Type', 'BD'],
          dtype='object')



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.5. Hàm info() kiểm tra phân loại Kiểu dữ liệu non-null, dtypes: datetime64[ns](1), float64(1), int64(55), object(3)</b>


```python
df.info()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 63 entries, 0 to 62
    Data columns (total 60 columns):
     #   Column  Non-Null Count  Dtype         
    ---  ------  --------------  -----         
     0   Date    63 non-null     datetime64[ns]
     1   S1      63 non-null     int64         
     2   S2      63 non-null     int64         
     3   S3      63 non-null     int64         
     4   S4      63 non-null     int64         
     5   S5      63 non-null     int64         
     6   S6      63 non-null     int64         
     7   S7      63 non-null     int64         
     8   S8      63 non-null     int64         
     9   S9      63 non-null     int64         
     10  S10     63 non-null     int64         
     11  S11     63 non-null     int64         
     12  S12     63 non-null     int64         
     13  S13     63 non-null     int64         
     14  S14     63 non-null     int64         
     15  S15     63 non-null     int64         
     16  S16     63 non-null     int64         
     17  S17     63 non-null     int64         
     18  S18     63 non-null     int64         
     19  S19     63 non-null     int64         
     20  S20     63 non-null     int64         
     21  S21     63 non-null     int64         
     22  S22     63 non-null     int64         
     23  S23     63 non-null     int64         
     24  S24     63 non-null     int64         
     25  S25     63 non-null     int64         
     26  S26     63 non-null     int64         
     27  S27     63 non-null     int64         
     28  S28     63 non-null     int64         
     29  S29     63 non-null     int64         
     30  S30     63 non-null     int64         
     31  S31     63 non-null     int64         
     32  S32     63 non-null     int64         
     33  S33     63 non-null     int64         
     34  S34     63 non-null     int64         
     35  S35     63 non-null     int64         
     36  S36     63 non-null     int64         
     37  S37     63 non-null     int64         
     38  S38     63 non-null     int64         
     39  S39     63 non-null     int64         
     40  S40     63 non-null     int64         
     41  S41     63 non-null     int64         
     42  S42     63 non-null     int64         
     43  S43     63 non-null     int64         
     44  S44     63 non-null     int64         
     45  S45     63 non-null     int64         
     46  S46     63 non-null     int64         
     47  S47     63 non-null     int64         
     48  S48     63 non-null     int64         
     49  S49     63 non-null     int64         
     50  S50     63 non-null     int64         
     51  S51     63 non-null     int64         
     52  S52     63 non-null     int64         
     53  S53     63 non-null     int64         
     54  S54     63 non-null     int64         
     55  S55     63 non-null     int64         
     56  ST      63 non-null     float64       
     57  Link    4 non-null      object        
     58  Type    1 non-null      object        
     59  BD      1 non-null      object        
    dtypes: datetime64[ns](1), float64(1), int64(55), object(3)
    memory usage: 29.7+ KB
    

<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.6. Hàm .isnull().sum() kiểm tra các giá trị supervisor nhập vào thiếu/đủ/thừa giá trị</b>


```python
df.isnull().sum()
```




    Date     0
    S1       0
    S2       0
    S3       0
    S4       0
    S5       0
    S6       0
    S7       0
    S8       0
    S9       0
    S10      0
    S11      0
    S12      0
    S13      0
    S14      0
    S15      0
    S16      0
    S17      0
    S18      0
    S19      0
    S20      0
    S21      0
    S22      0
    S23      0
    S24      0
    S25      0
    S26      0
    S27      0
    S28      0
    S29      0
    S30      0
    S31      0
    S32      0
    S33      0
    S34      0
    S35      0
    S36      0
    S37      0
    S38      0
    S39      0
    S40      0
    S41      0
    S42      0
    S43      0
    S44      0
    S45      0
    S46      0
    S47      0
    S48      0
    S49      0
    S50      0
    S51      0
    S52      0
    S53      0
    S54      0
    S55      0
    ST       0
    Link    59
    Type    62
    BD      62
    dtype: int64



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.7. Hàm .isnull() kiểm tra các giá trị supervisor nhập vào sai/đúng kiểu giá trị</b>


```python
df.isnull()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Date</th>
      <th>S1</th>
      <th>S2</th>
      <th>S3</th>
      <th>S4</th>
      <th>S5</th>
      <th>S6</th>
      <th>S7</th>
      <th>S8</th>
      <th>S9</th>
      <th>S10</th>
      <th>S11</th>
      <th>S12</th>
      <th>S13</th>
      <th>S14</th>
      <th>S15</th>
      <th>S16</th>
      <th>S17</th>
      <th>S18</th>
      <th>S19</th>
      <th>S20</th>
      <th>S21</th>
      <th>S22</th>
      <th>S23</th>
      <th>S24</th>
      <th>S25</th>
      <th>S26</th>
      <th>S27</th>
      <th>S28</th>
      <th>S29</th>
      <th>S30</th>
      <th>S31</th>
      <th>S32</th>
      <th>S33</th>
      <th>S34</th>
      <th>S35</th>
      <th>S36</th>
      <th>S37</th>
      <th>S38</th>
      <th>S39</th>
      <th>S40</th>
      <th>S41</th>
      <th>S42</th>
      <th>S43</th>
      <th>S44</th>
      <th>S45</th>
      <th>S46</th>
      <th>S47</th>
      <th>S48</th>
      <th>S49</th>
      <th>S50</th>
      <th>S51</th>
      <th>S52</th>
      <th>S53</th>
      <th>S54</th>
      <th>S55</th>
      <th>ST</th>
      <th>Link</th>
      <th>Type</th>
      <th>BD</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
    </tr>
    <tr>
      <th>1</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>2</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>3</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>4</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>5</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>6</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>7</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>8</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>9</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>10</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>11</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>12</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>13</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>14</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>15</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>16</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>17</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>18</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>19</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>20</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>21</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>22</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>23</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>24</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>25</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>26</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>27</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>28</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>29</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>30</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>31</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>32</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>33</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>34</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>35</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>36</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>37</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>38</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>39</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>40</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>41</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>42</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>43</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>44</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>45</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>46</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>47</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>48</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>49</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>50</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>51</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>52</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>53</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>54</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>55</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>56</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>57</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>58</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>59</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>60</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>61</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>62</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
  </tbody>
</table>
</div>



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.8. Hàm .duplicated().sum() kiểm tra các giá trị, tổng supervisor nhập vào bị trùng lặp giá trị</b>


```python
df.duplicated().sum()
```




    0



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.9. Hàm describe().T Bảng mở rộng tính toán các chỉ số:
 - max, 
 - min, 
 - 25% tối thiểu, 
 - 50% trung bình, 
 - 75% hiệu suất để kiểm tra tính hợp lệ của dữ liệu</b>


```python
#EDA
df.describe().T
# Trong hàm df.describe().T, cột "std" đại diện cho độ lệch chuẩn (standard deviation) của dữ liệu trong các cột tương ứng.
# Độ lệch chuẩn là một số đo mô tả mức độ phân tán của dữ liệu xung quanh giá trị trung bình.
# Công thức tính độ lệch chuẩn là căn bậc hai của phương sai (variance), và được tính bằng cách lấy căn bậc hai của trung bình của 
# bình phương của độ lệch của mỗi giá trị dữ liệu so với giá trị trung bình. Công thức chính xác như sau:
# std = sqrt(mean((x - x.mean())**2))
# Trong trường hợp của bạn, giá trị "std" là 1.8959 cho một cột và 2.03572 cho cột khác. 
# Khi so sánh giá trị độ lệch chuẩn giữa các cột, giá trị lớn hơn có nghĩa là dữ liệu trong cột đó có mức độ phân tán lớn hơn so với cột khác.
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>count</th>
      <th>mean</th>
      <th>min</th>
      <th>25%</th>
      <th>50%</th>
      <th>75%</th>
      <th>max</th>
      <th>std</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Date</th>
      <td>63</td>
      <td>2023-12-11 18:40:00</td>
      <td>2023-09-28 00:00:00</td>
      <td>2023-11-05 12:00:00</td>
      <td>2023-12-12 00:00:00</td>
      <td>2024-01-17 00:00:00</td>
      <td>2024-02-24 00:00:00</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>S1</th>
      <td>63.0</td>
      <td>106.873016</td>
      <td>103.0</td>
      <td>105.0</td>
      <td>107.0</td>
      <td>109.0</td>
      <td>110.0</td>
      <td>1.987802</td>
    </tr>
    <tr>
      <th>S2</th>
      <td>63.0</td>
      <td>96.47619</td>
      <td>94.0</td>
      <td>94.0</td>
      <td>96.0</td>
      <td>99.0</td>
      <td>100.0</td>
      <td>2.292042</td>
    </tr>
    <tr>
      <th>S3</th>
      <td>63.0</td>
      <td>117.714286</td>
      <td>113.0</td>
      <td>115.0</td>
      <td>118.0</td>
      <td>119.0</td>
      <td>122.0</td>
      <td>2.135934</td>
    </tr>
    <tr>
      <th>S4</th>
      <td>63.0</td>
      <td>95.666667</td>
      <td>91.0</td>
      <td>93.0</td>
      <td>97.0</td>
      <td>97.0</td>
      <td>98.0</td>
      <td>2.055677</td>
    </tr>
    <tr>
      <th>S5</th>
      <td>63.0</td>
      <td>109.301587</td>
      <td>107.0</td>
      <td>108.0</td>
      <td>109.0</td>
      <td>111.0</td>
      <td>112.0</td>
      <td>1.398558</td>
    </tr>
    <tr>
      <th>S6</th>
      <td>63.0</td>
      <td>97.174603</td>
      <td>94.0</td>
      <td>95.0</td>
      <td>98.0</td>
      <td>98.0</td>
      <td>101.0</td>
      <td>2.261456</td>
    </tr>
    <tr>
      <th>S7</th>
      <td>63.0</td>
      <td>91.460317</td>
      <td>88.0</td>
      <td>88.0</td>
      <td>92.0</td>
      <td>94.0</td>
      <td>97.0</td>
      <td>3.047079</td>
    </tr>
    <tr>
      <th>S8</th>
      <td>63.0</td>
      <td>110.952381</td>
      <td>108.0</td>
      <td>110.0</td>
      <td>111.0</td>
      <td>111.0</td>
      <td>116.0</td>
      <td>1.590583</td>
    </tr>
    <tr>
      <th>S9</th>
      <td>63.0</td>
      <td>113.936508</td>
      <td>108.0</td>
      <td>110.0</td>
      <td>115.0</td>
      <td>118.0</td>
      <td>119.0</td>
      <td>4.007545</td>
    </tr>
    <tr>
      <th>S10</th>
      <td>63.0</td>
      <td>98.698413</td>
      <td>94.0</td>
      <td>95.0</td>
      <td>100.0</td>
      <td>101.0</td>
      <td>103.0</td>
      <td>3.319711</td>
    </tr>
    <tr>
      <th>S11</th>
      <td>63.0</td>
      <td>115.571429</td>
      <td>113.0</td>
      <td>115.0</td>
      <td>115.0</td>
      <td>117.0</td>
      <td>118.0</td>
      <td>1.531542</td>
    </tr>
    <tr>
      <th>S12</th>
      <td>63.0</td>
      <td>113.285714</td>
      <td>110.0</td>
      <td>111.5</td>
      <td>113.0</td>
      <td>114.5</td>
      <td>117.0</td>
      <td>2.120777</td>
    </tr>
    <tr>
      <th>S13</th>
      <td>63.0</td>
      <td>99.349206</td>
      <td>94.0</td>
      <td>97.0</td>
      <td>99.0</td>
      <td>100.0</td>
      <td>105.0</td>
      <td>3.085652</td>
    </tr>
    <tr>
      <th>S14</th>
      <td>63.0</td>
      <td>98.190476</td>
      <td>93.0</td>
      <td>97.0</td>
      <td>98.0</td>
      <td>101.0</td>
      <td>101.0</td>
      <td>2.54544</td>
    </tr>
    <tr>
      <th>S15</th>
      <td>63.0</td>
      <td>97.714286</td>
      <td>94.0</td>
      <td>96.0</td>
      <td>97.0</td>
      <td>100.0</td>
      <td>100.0</td>
      <td>2.051188</td>
    </tr>
    <tr>
      <th>S16</th>
      <td>63.0</td>
      <td>93.126984</td>
      <td>90.0</td>
      <td>92.0</td>
      <td>94.0</td>
      <td>95.0</td>
      <td>95.0</td>
      <td>1.78246</td>
    </tr>
    <tr>
      <th>S17</th>
      <td>63.0</td>
      <td>98.412698</td>
      <td>94.0</td>
      <td>96.0</td>
      <td>98.0</td>
      <td>101.0</td>
      <td>104.0</td>
      <td>3.155307</td>
    </tr>
    <tr>
      <th>S18</th>
      <td>63.0</td>
      <td>110.84127</td>
      <td>108.0</td>
      <td>108.5</td>
      <td>110.0</td>
      <td>113.0</td>
      <td>116.0</td>
      <td>2.470512</td>
    </tr>
    <tr>
      <th>S19</th>
      <td>63.0</td>
      <td>104.492063</td>
      <td>102.0</td>
      <td>103.0</td>
      <td>105.0</td>
      <td>105.0</td>
      <td>108.0</td>
      <td>1.29357</td>
    </tr>
    <tr>
      <th>S20</th>
      <td>63.0</td>
      <td>104.349206</td>
      <td>99.0</td>
      <td>102.5</td>
      <td>104.0</td>
      <td>107.5</td>
      <td>108.0</td>
      <td>2.701008</td>
    </tr>
    <tr>
      <th>S21</th>
      <td>63.0</td>
      <td>98.0</td>
      <td>94.0</td>
      <td>96.0</td>
      <td>98.0</td>
      <td>101.0</td>
      <td>102.0</td>
      <td>2.596524</td>
    </tr>
    <tr>
      <th>S22</th>
      <td>63.0</td>
      <td>117.222222</td>
      <td>114.0</td>
      <td>116.0</td>
      <td>117.0</td>
      <td>118.0</td>
      <td>122.0</td>
      <td>1.912981</td>
    </tr>
    <tr>
      <th>S23</th>
      <td>63.0</td>
      <td>121.0</td>
      <td>116.0</td>
      <td>120.0</td>
      <td>120.0</td>
      <td>123.0</td>
      <td>124.0</td>
      <td>2.071309</td>
    </tr>
    <tr>
      <th>S24</th>
      <td>63.0</td>
      <td>112.126984</td>
      <td>108.0</td>
      <td>110.0</td>
      <td>112.0</td>
      <td>114.0</td>
      <td>116.0</td>
      <td>2.098325</td>
    </tr>
    <tr>
      <th>S25</th>
      <td>63.0</td>
      <td>102.079365</td>
      <td>100.0</td>
      <td>101.0</td>
      <td>102.0</td>
      <td>103.0</td>
      <td>104.0</td>
      <td>1.45138</td>
    </tr>
    <tr>
      <th>S26</th>
      <td>63.0</td>
      <td>98.428571</td>
      <td>94.0</td>
      <td>97.0</td>
      <td>99.0</td>
      <td>100.0</td>
      <td>103.0</td>
      <td>2.353544</td>
    </tr>
    <tr>
      <th>S27</th>
      <td>63.0</td>
      <td>95.587302</td>
      <td>92.0</td>
      <td>94.0</td>
      <td>95.0</td>
      <td>97.0</td>
      <td>101.0</td>
      <td>2.084001</td>
    </tr>
    <tr>
      <th>S28</th>
      <td>63.0</td>
      <td>93.380952</td>
      <td>89.0</td>
      <td>90.5</td>
      <td>94.0</td>
      <td>97.0</td>
      <td>97.0</td>
      <td>3.118253</td>
    </tr>
    <tr>
      <th>S29</th>
      <td>63.0</td>
      <td>113.539683</td>
      <td>110.0</td>
      <td>112.0</td>
      <td>113.0</td>
      <td>115.0</td>
      <td>116.0</td>
      <td>1.838876</td>
    </tr>
    <tr>
      <th>S30</th>
      <td>63.0</td>
      <td>101.777778</td>
      <td>99.0</td>
      <td>101.0</td>
      <td>101.0</td>
      <td>103.0</td>
      <td>103.0</td>
      <td>1.113617</td>
    </tr>
    <tr>
      <th>S31</th>
      <td>63.0</td>
      <td>104.047619</td>
      <td>103.0</td>
      <td>103.0</td>
      <td>103.0</td>
      <td>105.0</td>
      <td>108.0</td>
      <td>1.407681</td>
    </tr>
    <tr>
      <th>S32</th>
      <td>63.0</td>
      <td>118.587302</td>
      <td>115.0</td>
      <td>116.0</td>
      <td>117.0</td>
      <td>122.0</td>
      <td>124.0</td>
      <td>3.406043</td>
    </tr>
    <tr>
      <th>S33</th>
      <td>63.0</td>
      <td>115.111111</td>
      <td>111.0</td>
      <td>114.0</td>
      <td>116.0</td>
      <td>116.5</td>
      <td>117.0</td>
      <td>1.751599</td>
    </tr>
    <tr>
      <th>S34</th>
      <td>63.0</td>
      <td>112.650794</td>
      <td>107.0</td>
      <td>109.0</td>
      <td>112.0</td>
      <td>116.0</td>
      <td>120.0</td>
      <td>4.04873</td>
    </tr>
    <tr>
      <th>S35</th>
      <td>63.0</td>
      <td>105.428571</td>
      <td>102.0</td>
      <td>103.5</td>
      <td>105.0</td>
      <td>107.5</td>
      <td>111.0</td>
      <td>2.780777</td>
    </tr>
    <tr>
      <th>S36</th>
      <td>63.0</td>
      <td>100.730159</td>
      <td>97.0</td>
      <td>101.0</td>
      <td>101.0</td>
      <td>101.0</td>
      <td>102.0</td>
      <td>0.970639</td>
    </tr>
    <tr>
      <th>S37</th>
      <td>63.0</td>
      <td>93.095238</td>
      <td>86.0</td>
      <td>92.0</td>
      <td>94.0</td>
      <td>96.0</td>
      <td>96.0</td>
      <td>3.019903</td>
    </tr>
    <tr>
      <th>S38</th>
      <td>63.0</td>
      <td>96.047619</td>
      <td>92.0</td>
      <td>94.0</td>
      <td>95.0</td>
      <td>96.5</td>
      <td>103.0</td>
      <td>2.732295</td>
    </tr>
    <tr>
      <th>S39</th>
      <td>63.0</td>
      <td>96.968254</td>
      <td>94.0</td>
      <td>94.0</td>
      <td>97.0</td>
      <td>99.0</td>
      <td>100.0</td>
      <td>2.33465</td>
    </tr>
    <tr>
      <th>S40</th>
      <td>63.0</td>
      <td>103.190476</td>
      <td>100.0</td>
      <td>102.0</td>
      <td>102.0</td>
      <td>104.5</td>
      <td>108.0</td>
      <td>2.169117</td>
    </tr>
    <tr>
      <th>S41</th>
      <td>63.0</td>
      <td>117.746032</td>
      <td>114.0</td>
      <td>116.0</td>
      <td>118.0</td>
      <td>119.0</td>
      <td>120.0</td>
      <td>1.731755</td>
    </tr>
    <tr>
      <th>S42</th>
      <td>63.0</td>
      <td>110.412698</td>
      <td>108.0</td>
      <td>109.0</td>
      <td>110.0</td>
      <td>112.0</td>
      <td>114.0</td>
      <td>1.897663</td>
    </tr>
    <tr>
      <th>S43</th>
      <td>63.0</td>
      <td>114.301587</td>
      <td>111.0</td>
      <td>113.0</td>
      <td>113.0</td>
      <td>117.0</td>
      <td>117.0</td>
      <td>2.037035</td>
    </tr>
    <tr>
      <th>S44</th>
      <td>63.0</td>
      <td>118.52381</td>
      <td>113.0</td>
      <td>118.0</td>
      <td>119.0</td>
      <td>120.0</td>
      <td>120.0</td>
      <td>1.644709</td>
    </tr>
    <tr>
      <th>S45</th>
      <td>63.0</td>
      <td>102.539683</td>
      <td>100.0</td>
      <td>101.0</td>
      <td>101.0</td>
      <td>105.0</td>
      <td>105.0</td>
      <td>1.847626</td>
    </tr>
    <tr>
      <th>S46</th>
      <td>63.0</td>
      <td>109.714286</td>
      <td>105.0</td>
      <td>109.0</td>
      <td>109.0</td>
      <td>111.0</td>
      <td>114.0</td>
      <td>2.105512</td>
    </tr>
    <tr>
      <th>S47</th>
      <td>63.0</td>
      <td>116.333333</td>
      <td>108.0</td>
      <td>115.0</td>
      <td>118.0</td>
      <td>119.0</td>
      <td>120.0</td>
      <td>3.287317</td>
    </tr>
    <tr>
      <th>S48</th>
      <td>63.0</td>
      <td>110.253968</td>
      <td>104.0</td>
      <td>107.0</td>
      <td>110.0</td>
      <td>113.0</td>
      <td>115.0</td>
      <td>3.754431</td>
    </tr>
    <tr>
      <th>S49</th>
      <td>63.0</td>
      <td>113.539683</td>
      <td>111.0</td>
      <td>111.0</td>
      <td>113.0</td>
      <td>114.0</td>
      <td>119.0</td>
      <td>2.650778</td>
    </tr>
    <tr>
      <th>S50</th>
      <td>63.0</td>
      <td>101.666667</td>
      <td>97.0</td>
      <td>100.0</td>
      <td>103.0</td>
      <td>104.0</td>
      <td>105.0</td>
      <td>2.293047</td>
    </tr>
    <tr>
      <th>S51</th>
      <td>63.0</td>
      <td>117.793651</td>
      <td>115.0</td>
      <td>116.0</td>
      <td>118.0</td>
      <td>119.0</td>
      <td>122.0</td>
      <td>2.017334</td>
    </tr>
    <tr>
      <th>S52</th>
      <td>63.0</td>
      <td>104.492063</td>
      <td>98.0</td>
      <td>100.5</td>
      <td>103.0</td>
      <td>109.5</td>
      <td>112.0</td>
      <td>4.624176</td>
    </tr>
    <tr>
      <th>S53</th>
      <td>63.0</td>
      <td>111.888889</td>
      <td>109.0</td>
      <td>110.0</td>
      <td>112.0</td>
      <td>114.0</td>
      <td>114.0</td>
      <td>1.814912</td>
    </tr>
    <tr>
      <th>S54</th>
      <td>63.0</td>
      <td>98.492063</td>
      <td>97.0</td>
      <td>97.0</td>
      <td>98.0</td>
      <td>100.0</td>
      <td>101.0</td>
      <td>1.644865</td>
    </tr>
    <tr>
      <th>S55</th>
      <td>63.0</td>
      <td>102.444444</td>
      <td>100.0</td>
      <td>101.0</td>
      <td>103.0</td>
      <td>103.0</td>
      <td>107.0</td>
      <td>1.643931</td>
    </tr>
    <tr>
      <th>ST</th>
      <td>63.0</td>
      <td>105.867662</td>
      <td>102.0</td>
      <td>104.015</td>
      <td>105.763636</td>
      <td>107.735</td>
      <td>109.67</td>
      <td>2.202043</td>
    </tr>
  </tbody>
</table>
</div>



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Vaidate and Cleaning Data</b></h2>
<b>3.10. Hàm describe(include="object") kiểm tra tính hợp lệ của dữ liệu dạng Object gồm: string, blob, clob, vchar</b>


```python
df.describe(include="object")
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Link</th>
      <th>Type</th>
      <th>BD</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>4</td>
      <td>1</td>
      <td>1</td>
    </tr>
    <tr>
      <th>unique</th>
      <td>4</td>
      <td>1</td>
      <td>1</td>
    </tr>
    <tr>
      <th>top</th>
      <td>https://vietlott.vn/vi/choi/power-6-55/thong-k...</td>
      <td>P7B55</td>
      <td>01.08.2017</td>
    </tr>
    <tr>
      <th>freq</th>
      <td>1</td>
      <td>1</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
</div>



<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.1. Hàm sns.kdeplot Biểu diễn mật độ và độ thay đổi dữ liệu số</b>


```python
import warnings
warnings.filterwarnings('ignore')
for i in df.select_dtypes(include="number").columns:
    plt.figure(figsize=(15,6))
    sns.kdeplot(data=df,x=i)
    plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_45.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_46.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_47.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_48.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_49.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_50.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_51.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_52.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_53.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_54.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_27_55.png)
    


<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.2. Hàm sns.kdeplot mở rộng so sánh với Giá trị thực để xác định độ thay đổi dữ liệu số</b>


```python
#Để vẽ đồ thị mật độ (density plot) kèm theo độ lệch chuẩn (standard deviation),
#bạn có thể sử dụng thư viện seaborn và matplotlib trong Python. Dưới đây là một ví dụ về cách thực hiện điều này:
# Trong đoạn mã trên, chúng ta sử dụng vòng lặp để duyệt qua từng cột là kiểu dữ liệu số trong dataframe (df).
#Sau đó, chúng ta vẽ đồ thị mật độ bằng hàm kdeplot từ thư viện seaborn. 
#Để xác định độ lệch chuẩn, chúng ta sử dụng hàm mean() để tính giá trị trung bình và hàm std() 
#để tính độ lệch chuẩn của cột tương ứng. Cuối cùng, chúng ta sử dụng hàm axvline() từ matplotlib 
#để vẽ các đường dọc đại diện cho giá trị trung bình và độ lệch chuẩn.
# Lưu ý rằng đoạn mã trên giả định rằng dữ liệu trong dataframe của bạn đã được đọc và xử lý đúng cách trước đó.

import seaborn as sns
import matplotlib.pyplot as plt

# Vẽ đồ thị mật độ kèm theo độ lệch chuẩn
for col in df.select_dtypes(include="number").columns:
    plt.figure(figsize=(15, 6))
    sns.kdeplot(data=df, x=col)
    mean = df[col].mean()
    std = df[col].std()
    plt.axvline(x=mean, color='r', linestyle='--', label='Mean')
    plt.axvline(x=mean + std, color='g', linestyle='--', label='Mean + Std')
    plt.axvline(x=mean - std, color='g', linestyle='--', label='Mean - Std')
    plt.legend()
    plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_45.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_46.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_47.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_48.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_49.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_50.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_51.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_52.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_53.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_54.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_29_55.png)
    


<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.3. Hàm sns.boxplot mở rộng so sánh với Giá trị thực để xác định độ thay đổi / tổng từng giá trị của dữ liệu số</b>

- <b>Chú thích:</b>
    <i>Hàm sns.boxplot trong thư viện Seaborn được sử dụng để vẽ biểu đồ hộp (box plot). Biểu đồ hộp cho phép chúng ta hiển thị phân phối của một biến dữ liệu và các thông số thống kê liên quan.</i>
    <i>
Thông qua biểu đồ hộp, chúng ta có thể trực quan hóa các thông số như giá trị trung vị (median), phạm vi (range), tứ phân vị (quartiles), và các giá trị ngoại lệ (outliers). Điều này giúp chúng ta có cái nhìn tổng quan về sự phân bố và biến động của dữ liệ</i>u    <i>

Tuy nhiên, trong phân tích giá trị về diễn biến tổng khối lượng so với giá trị diễn biến thay đổi như nến (volume trong chứng khoán), biểu đồ hộp có thể không phù 
  ợp. Thông thường, biểu đồ hộp được sử dụng để phân tích các biến dữ liệu số (numerical variables) và không có sự phụ thuộc giữa các mẫu dữ l</i>i    <i>u.

Trong trường hợp giá trị diễn biến tổng khối lượng và giá trị diễn biến thay đổi như nến trong chứng khoán, có thể sử dụng các biểu đồ khác như biểu đồ đường (line plot) hoặc biểu đồ thanh (bar plot) để biểu diễn sự biến đổi của dữ liệu theo thời gian hoặc các nhóm khác</i> nhau.


```python
for i in df.select_dtypes(include="number").columns:
    plt.figure(figsize=(15,6))
    sns.boxplot(data=df,x=i)
    plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_45.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_46.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_47.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_48.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_49.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_50.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_51.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_52.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_53.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_54.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_31_55.png)
    


<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.4. Hàm sns.scatterplot so sánh với Giá trị thực để xác định một độ phân bố và độ thay đổi dữ liệu số</b>
<b>Chú thích:</b>
<i>hàm sns.scatterplot. Hàm này trong thư viện Seaborn được sử dụng để tạo biểu đồ phân tán (scatter plot), 
giúp chúng ta quan sát và so sánh mối quan hệ giữa hai biến dữ liệu số.</i>

<i>Biểu đồ phân tán biểu thị các điểm dữ liệu trên một không gian hai chiều, 
trong đó mỗi điểm dữ liệu được đại diện bởi một điểm trên biểu đồ. 
Trục x và trục y thường biểu thị hai biến dữ liệu mà chúng ta muốn so sánh. 
Điểm dữ liệu trên biểu đồ phân tán có thể có các mức độ tương quan khác nhau, 
từ tương quan dương (các điểm tăng theo cùng một hướng) đến tương quan âm 
(các điểm giảm theo cùng một hướng) và không có tương quan.</i>

<i>Biểu đồ phân tán giúp chúng ta đánh giá mức độ phân bố và độ thay đổi của dữ liệu số. 
Nó cho phép chúng ta xem xét các mẫu dữ liệu và tìm hiểu mối quan hệ giữa các biến số. 
Bằng cách xem xét biểu đồ phân tán, chúng ta có thể nhận ra các mẫu, xu hướng và sự biến đổi trong dữ liệu.</i>

<i>Tóm lại, hàm sns.scatterplot cho phép chúng ta so sánh và phân tích mối quan hệ giữa hai biến số, 
từ đó xác định được độ phân bố và độ thay đổi của dữ liệu số.</i>


```python
import seaborn as sns
import matplotlib.pyplot as plt

for i in ['S1', 'S2', 'S3', 'S4', 'S5', 'S6', 'S7', 'S8', 'S9',
       'S10', 'S11', 'S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19',
       'S20', 'S21', 'S22', 'S23', 'S24', 'S25', 'S26', 'S27', 'S28', 'S29',
       'S30', 'S31', 'S32', 'S33', 'S34', 'S35', 'S36', 'S37', 'S38', 'S39',
       'S40', 'S41', 'S42', 'S43', 'S44', 'S45', 'S46', 'S47', 'S48', 'S49',
       'S50', 'S51', 'S52', 'S53', 'S54', 'S55']:
    plt.figure(figsize=(15,6))
    sns.scatterplot(data=df,y='Date',x=i)
    plt.grid()
    plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_45.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_46.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_47.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_48.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_49.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_50.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_51.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_52.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_53.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_33_54.png)
    


<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.5. Hàm sns.kdeplot và sns.scatterplot có thể được kết hợp với nhau để cung cấp một cái nhìn toàn diện hơn 
về phân bố và mối quan hệ giữa hai biến số.</b>
<b>Chú thích:</b>

<i>Hàm sns.kdeplot trong thư viện Seaborn được sử dụng để vẽ đồ thị mật độ kernel (kernel density plot), 
biểu diễn phân bố xác suất của một biến số. Nó tạo ra một đường cong mượt để cho thấy mật độ xác suất của dữ liệu. 
Điều này giúp chúng ta xác định các đỉnh, đồi, và đáy của phân bố và hiểu rõ hơn về phân phối của biến số.</i>

<i>Khi kết hợp với hàm sns.scatterplot, chúng ta có thể đồng thời hiển thị cả mô hình phân bố và mối quan hệ giữa hai biến số. 
Bằng cách sử dụng sns.kdeplot để vẽ đường cong mật độ kernel cho mỗi biến số và sử dụng sns.scatterplot để vẽ các điểm dữ liệu 
tương ứng, chúng ta có thể quan sát cả mô hình phân bố và mối quan hệ tương quan giữa hai biến.</i>

<i>Việc kết hợp hai hàm này cho phép chúng ta nhìn thấy một cách trực quan mối quan hệ giữa các biến số và biết được cách 
chúng phân bố trong không gian. 
Điều này có thể giúp chúng ta tìm ra các mẫu, xu hướng, và sự biến đổi trong dữ liệu, 
cung cấp thông tin quan trọng cho phân tích và hiểu rõ hơn về mối quan hệ giữa các biến số.</i>

<i>Tóm lại, việc kết hợp hàm sns.kdeplot và sns.scatterplot cho phép chúng ta trực quan hóa đồ thị mật độ kernel và 
biểu đồ phân tán để cung cấp cái nhìn toàn diện hơn về phân bố và mối quan hệ giữa hai biến số.</i>


```python
import seaborn as sns
import matplotlib.pyplot as plt

# Vẽ đồ thị phân bố sắp xếp giá trị số lần theo ngày
for i in ['S1', 'S2', 'S3', 'S4', 'S5', 'S6', 'S7', 'S8', 'S9',
       'S10', 'S11', 'S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19',
       'S20', 'S21', 'S22', 'S23', 'S24', 'S25', 'S26', 'S27', 'S28', 'S29',
       'S30', 'S31', 'S32', 'S33', 'S34', 'S35', 'S36', 'S37', 'S38', 'S39',
       'S40', 'S41', 'S42', 'S43', 'S44', 'S45', 'S46', 'S47', 'S48', 'S49',
       'S50', 'S51', 'S52', 'S53', 'S54', 'S55']:
    plt.figure(figsize=(15, 6))
    sns.kdeplot(data=df, y='Date', x=i)
    sns.scatterplot(data=df, y='Date', x=i, color='red')
    std = df[i].std()
    plt.axvline(x=std, color='g', linestyle='--', label='Std')
    plt.xlabel(i + 'std')
    plt.ylabel('Date')
    plt.legend()
    plt.grid()
    plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_45.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_46.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_47.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_48.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_49.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_50.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_51.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_52.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_53.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_35_54.png)
    


![image.png](864065ad-8f3b-4658-858f-421054678297.png)

- Điều này cho thấy việc tổ chức dữ liệu chi tiết phải được nghiên cứu và sửa lại thành mảng ma trận chữ nhật có cột thể hiện 7 số hãng và dòng phải có tối thiểu 29 - 31 dòng.
- Vị trí các số hạng phải được bố trí ở các cột và khi thay đổi theo giải quay hàng kỳ sẽ chỉ thay đổi theo dòng và cột (các giá trị cũ chỉ thay đổi xuống theo từng dòng).

<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.6. Thư viện networkx và các hàm như nx.Graph(), add_node(), spring_layout(), và draw_networkx() được kết hợp để 
làm việc với đồ thị (graph) và vẽ đồ thị một cách trực quan.</b>
<b>Chú thích:</b>
<i>- Thư viện networkx cung cấp các công cụ và chức năng để làm việc với các loại đồ thị, bao gồm đồ thị vô hướng, 
đồ thị có hướng, đồ thị đa đỉnh và đa cung, và nhiều hơn nữa. 
Một trong những đối tượng quan trọng trong networkx là lớp Graph() để tạo và quản lý đồ thị.</i>
<i>- Hàm add_node() được sử dụng để thêm đỉnh (node) vào đồ thị. 
Trong ví dụ của bạn, add_node(f"{i+1}.{j+1}", label=number) thêm một đỉnh vào đồ thị với tên là f"{i+1}.{j+1}" 
và thuộc tính label có giá trị là number.</i>
<i>- Hàm spring_layout() được sử dụng để xác định vị trí của các đỉnh trong đồ thị bằng phương pháp spring layout. 
Nó sắp xếp các đỉnh sao cho các đỉnh có mối quan hệ gần nhau sẽ được đặt gần nhau hơn trên không gian.</i>
<i>- Cuối cùng, hàm draw_networkx() được sử dụng để vẽ đồ thị trực quan dựa trên các thông tin về đỉnh và cung đã được thêm vào đồ thị. 
Nó tạo ra một biểu đồ với đỉnh và cung được hiển thị một cách rõ ràng và trực quan.</i>
Vì vậy, bằng cách kết hợp thư viện networkx và các hàm như nx.Graph(), add_node(), spring_layout(), và draw_networkx(), 
chúng ta có thể tạo và quản lý đồ thị, xác định vị trí của các đỉnh trong đồ thị, và vẽ đồ thị một cách trực quan 
để hiển thị mối quan hệ giữa các đỉnh.</i>


```python
# Lập bảng ma trận nhiều kỳ quay lote > Chart Cluster Stack P7B55 (17.2.2024)
import networkx as nx
import matplotlib.pyplot as plt

# Tạo đồ thị
G = nx.Graph()

# Thêm các nút vào đồ thị
sequences = [
    [60,61,62,63,64,65,66,67,68,69], #x???
    [8,12,17,27,38,55,47], #1
    [3,7,18,19,21,26], #2
    [22,31,34,49], #3
    [11,35,36,42], #4
    [24,39,46,51], #5
    [4,6,13],  #6
    [32,40],   #7
    [2,9,10,52],  #8
    [41],  #9
    [48],  #10
    [23],  #11
    [25,29,54], #12
    [20,33],  #13
    [14,43],  #14
    [1,5],  #15
    [28,44],  #16
    [16,45,50,53],  #17
    [15],  #18
    [37],  #19
    [],  #20
    [],  #21
    [30],  #22
    [],  #23
    [],  #24
    [],  #25
    [],  #26
    [],  #27
    [],  #28
    [],  #29 
]
#10 chọn liên tiếp tăng sau 10 kỳ gần nhất: 3(10), 26(10), 2(11), 7(14), 8(29), 13(13), 28(17), 30(11), 31(12), 33(14), 35(21), 40(21), 44(13)
for i, sequence in enumerate(sequences):
    for j, number in enumerate(sequence):
        G.add_node(f"{i+1}.{j+1}", label=number)

# Thêm các cạnh cho quan hệ hình cây số học
for i in range(len(sequences)-1):
    for j in range(len(sequences[i])):
        G.add_edge(f"{i+1}.{j+1}", f"{i+2}.{j//2+1}")

# Vẽ đồ thị
pos = nx.spring_layout(G)  # Vị trí các nút
labels = nx.get_node_attributes(G, 'label')  # Nhãn của các nút

plt.figure(figsize=(15, 6))
nx.draw_networkx(G, pos, labels=labels, node_size=100, font_size=9, font_color='red', node_color='none', edge_color='gray')
plt.axis('off')
plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_38_0.png)
    


<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.7. Một biểu đồ phân tán (scatter plot) với sự sử dụng của thư viện Matplotlib</b>
<b>Mục đích chính của đoạn mã này là:</b>
<i>- Tạo dữ liệu ngẫu nhiên: Đầu tiên, dữ liệu ngẫu nhiên được tạo ra với 3 chiều (x, y, scale). 
Biến x và y chứa các giá trị ngẫu nhiên từ danh sách đã cho, còn biến scale chứa các giá trị ngẫu nhiên từ danh sách 
đã cho nhưng được nhân với 3.</i>
<i>- Tạo đồ thị: Một đối tượng hình ảnh (figure) và trục (axes) được tạo ra sử dụng hàm plt.subplots(). 
Kích thước của hình ảnh được thiết lập theo kích thước cửa sổ màn hình. 
Điều này đảm bảo rằng biểu đồ sẽ phù hợp với kích thước hiển thị trên màn hình.</i>
<i>- Vẽ biểu đồ phân tán: Sử dụng hàm ax.scatter(), biểu đồ phân tán được vẽ với các điểm dữ liệu được 
xác định bởi các giá trị x, y và scale. Màu sắc của các điểm được xác định bởi scale và kích thước của các điểm được xác định 
bởi giá trị tuyệt đối của scale nhân với 3.</i>
<i>- Thiết lập tiêu đề và nhãn trục: Tiêu đề của biểu đồ được đặt là "Some random data, created with JupyterLab!". 
Các nhãn trục x và y được thiết lập bằng cách sử dụng các giá trị duy nhất từ dữ liệu x và y.</i>
<i>- Đặt tỉ lệ và lưới: Tỉ lệ của trục y được đặt là 'auto', tạo ra một biểu đồ có tỉ lệ tự động. 
Lưới được thêm vào biểu đồ bằng cách sử dụng hàm plt.grid().</i>
<i> -Hiển thị biểu đồ: Cuối cùng, biểu đồ được hiển thị bằng cách sử dụng hàm plt.show().</i>
<i> -Tóm lại, đoạn mã trên được sử dụng để tạo ra một biểu đồ phân tán với dữ liệu ngẫu nhiên, mô tả các giá trị của x, y và scale. 
Mục đích của nó là trực quan hóa dữ liệu và hiển thị biểu đồ phân tán trên màn hình.</i>


```python
from matplotlib import pyplot as plt
import numpy as np

# Generate 100 random data points along 3 dimensions, ranging from 1 to 45
x = np.random.choice([5,8,11,19,25,30,31,36,55], size=56)
y = np.random.choice([1,2,3,4,5,6,8,9,10,11,12,13,14,15,16,17,18,19,21,22,24,26,29,30,31,32,33,34,36,37,38,39,41,42,43,44,45,47,48,50,51,52,53,54,55], size=56)
scale = np.random.choice([1,2,3,5,7,9,10,11,12,14,15,16,18,20,21,22,23,25,27,28,29,30,31,32,33,35,37,38,39,40,41,42,43,44,45,48,49,50,51,52,53], size=56)

# Tạo hình ảnh với kích thước cửa sổ màn hình
figure_width, figure_height = plt.rcParams['figure.figsize']
fig, ax = plt.subplots(figsize=(figure_width, figure_height))
#fig, ax = plt.subplots()

# Map each onto a scatterplot we'll create with Matplotlib
ax.scatter(x=x, y=y, c=scale, s=np.abs(scale)*3)
ax.set(title="Some random data, created with JupyterLab!")


# Thêm label tên các số trên trục y
yticks = np.unique(y)
xticks = np.unique(x)
ax.set_xticks(xticks)
ax.set_xticklabels(xticks)
ax.set_yticks(yticks)
ax.set_yticklabels(yticks)

# Đặt tỉ lệ cho trục y
ax.set_aspect('auto')
plt.grid()
plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_40_0.png)
    



```python
from mpl_toolkits.mplot3d import Axes3D
from matplotlib import pyplot as plt
import numpy as np

# Generate 100 random data points along 3 dimensions, ranging from 1 to 45
x = np.random.choice([1,2,3,5,7,9,10,11,12,14,15,16,18,20,21,22,23,25,27,28,29,30,31,32,33,35,37,38,39,40,41,42,43,44,45,48,49,50,51,52,53], size=45)
y = np.random.choice([1,2,3,5,7,9,10,11,12,14,15,16,18,20,21,22,23,25,27,28,29,30,31,32,33,35,37,38,39,40,41,42,43,44,45,48,49,50,51,52,53], size=45)
scale = np.random.choice([1,2,3,5,7,9,10,11,12,14,15,16,18,20,21,22,23,25,27,28,29,30,31,32,33,35,37,38,39,40,41,42,43,44,45,48,49,50,51,52,53], size=45)

fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')

# Map each onto a 3D scatterplot
ax.scatter(x, y, scale)

ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Scale')
ax.set_title('Some random data, created with JupyterLab!')

plt.show()

```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_41_0.png)
    



```python
from mpl_toolkits.mplot3d import Axes3D
from matplotlib import pyplot as plt
import numpy as np

# Generate random data points along 6 dimensions
x = np.random.choice(range(1, 10), size=100)
y = np.random.choice(range(1, 10), size=100)
z = np.random.choice(range(1, 10), size=100)
a = np.random.choice(range(1, 10), size=100)
b = np.random.choice(range(1, 10), size=100)
c = np.random.choice(range(1, 10), size=100)

fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')

# Map each onto a 3D scatterplot
ax.scatter(x, y, z, c=a, s=b*10, alpha=c/10)

ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
ax.set_title('6D Data')

plt.show()

```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_42_0.png)
    



```python
import numpy as np

# Assuming you have sequences as a list of lists
sequences = [
[33,35,14,1,2],
[9,20,12,5,27],
[52,18,40,38,16],
[28,21,7,42,43],
[11,45,44,32,23],
[37,15,53,50,51],
[31,29,30,10,22],
[25,39,49,41,48],
]

# Step 1: Calculate Correlation
correlation_matrix = np.corrcoef(sequences)

# Step 2: Calculate Density
density_values = [len(seq) / float(max(len(seq) for seq in sequences)) for seq in sequences]

# Step 3: Calculate Rating (using a custom complexity metric)
def calculate_rating(sequence):
    # Implement your complexity metric here and return the rating
    # This can involve calculations based on the values and patterns within the sequence
    rating = ...
    return rating

ratings = [calculate_rating(seq) for seq in sequences]

# Print the correlation, density, and rating for each sequence
for i, sequence in enumerate(sequences):
    print(f"Sequence {i+1}:")
    print(f"Correlation: {correlation_matrix[i]}")
    print(f"Density: {density_values[i]}")
    print(f"Rating: {ratings[i]}")
    print()
```

    Sequence 1:
    Correlation: [ 1.         -0.02936609  0.18658581 -0.51864066 -0.00318339 -0.82641389
      0.76148697 -0.66801501]
    Density: 1.0
    Rating: Ellipsis
    
    Sequence 2:
    Correlation: [-0.02936609  1.         -0.85191055  0.12806596  0.08825973 -0.19775868
      0.2628589   0.42467207]
    Density: 1.0
    Rating: Ellipsis
    
    Sequence 3:
    Correlation: [ 0.18658581 -0.85191055  1.         -0.24397437 -0.40341927  0.27814777
      0.11889916 -0.56886749]
    Density: 1.0
    Rating: Ellipsis
    
    Sequence 4:
    Correlation: [-0.51864066  0.12806596 -0.24397437  1.         -0.54861518  0.21385337
     -0.73000925 -0.08323958]
    Density: 1.0
    Rating: Ellipsis
    
    Sequence 5:
    Correlation: [-0.00318339  0.08825973 -0.40341927 -0.54861518  1.         -0.21661886
      0.01973973  0.61254202]
    Density: 1.0
    Rating: Ellipsis
    
    Sequence 6:
    Correlation: [-0.82641389 -0.19775868  0.27814777  0.21385337 -0.21661886  1.
     -0.41447526  0.45999213]
    Density: 1.0
    Rating: Ellipsis
    
    Sequence 7:
    Correlation: [ 0.76148697  0.2628589   0.11889916 -0.73000925  0.01973973 -0.41447526
      1.         -0.25620995]
    Density: 1.0
    Rating: Ellipsis
    
    Sequence 8:
    Correlation: [-0.66801501  0.42467207 -0.56886749 -0.08323958  0.61254202  0.45999213
     -0.25620995  1.        ]
    Density: 1.0
    Rating: Ellipsis
    
    

<h2><b>5. Các Hàm thủ tục nâng cao trong kiểm toán Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b>:</h2>
<b>- Rating đánh giá:</b>
<b>- Xác định quan hệ giữa các số đã chọn theo chuỗi Thời gian</b>
<b>- Mật độ Số đã chọn Desity</b>
<b>- Xác định 7 số có khả năng</b>


```python
import numpy as np
import pandas as pd
import seaborn as sns
from matplotlib import pyplot as plt

df = pd.read_csv(r"C:\Python311\workspaces\P6B55.csv")
latest_date = '2024-02-17'

def analyze_lottery_numbers(df, latest_date):
    pd.set_option("display.max_rows", df.shape[0]+1)
    pd.set_option("display.max_columns", 60)
    
    numbers = ['S1', 'S2', 'S3', 'S4', 'S5', 'S6', 'S7', 'S8', 'S9',
               'S10', 'S11', 'S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19',
               'S20', 'S21', 'S22', 'S23', 'S24', 'S25', 'S26', 'S27', 'S28', 'S29',
               'S30', 'S31', 'S32', 'S33', 'S34', 'S35', 'S36', 'S37', 'S38', 'S39',
               'S40', 'S41', 'S42', 'S43', 'S44', 'S45', 'S46', 'S47', 'S48', 'S49',
               'S50', 'S51', 'S52', 'S53', 'S54', 'S55']
    
    # Tạo một mảng màu tùy chỉnh với màu sắc tương phản rõ ràng
    custom_palette = ['#FF0000', '#00FF00', '#0000FF', '#FFFF00', '#FF00FF', '#00FFFF', '#FF8000', '#8000FF', '#00FF80',
                      '#808080', '#800000', '#008000', '#000080', '#808000', '#800080', '#008080', '#C0C0C0', '#FF8080',
                      '#80FF80', '#8080FF', '#FFFF80', '#FF80FF', '#80FFFF', '#FFBF00', '#BF00FF', '#00FFBF', '#A0A0A0',
                      '#BF0000', '#00BF00', '#0000BF', '#BFBF00', '#BF00BF', '#00BFBF', '#404040', '#400000', '#004000',
                      '#000040', '#404000', '#400040', '#004040', '#606060', '#400000', '#004000', '#000040', '#606000',
                      '#606040', '#004060', '#808080', '#004000', '#000040', '#400040', '#808000', '#808040', '#004080',
                      '#A0A0A0', '#008000', '#000080', '#800080', '#A0A000', '#A000A0', '#0080A0']
    
    plt.figure(figsize=(12, 10))
    for i, number in enumerate(numbers):
        sns.scatterplot(data=df, y='Date', x=number, color=custom_palette[i], label=number)
    plt.grid()
    
    # Tạo biểu đồ màu sắc như thanh màu sắc bên cạnh biểu đồ chính
    color_legend = [plt.Line2D([0], [0], marker='o', color='w', markerfacecolor=custom_palette[i], markersize=10) for i in range(len(numbers))]
    plt.legend(color_legend, numbers, title='Numbers', loc='lower center', bbox_to_anchor=(0.4, -0.3), ncol=9)
    plt.show()


analyze_lottery_numbers(df, latest_date)
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_45_0.png)
    



```python
#Tập hợp 95 <= [] <= 109 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers

sequence = [1,2,4,6,7,10,13,14,15,16,17,19,20,21,25,26,27,28,30,31,35,36,37,38,39,40,45,50,54,55]
k = 3
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 110 - 121 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers

sequence = [3,5,8,9,11,12,18,22,24,29,33,34,41,42,43,44,46,47,48,49,51,52,53]
k = 3
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 124 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers

sequence = [23,32]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

```

    [27, 39, 20]
    [49, 24, 8]
    [23]
    


```python
Mão:54	26 / 47 16
#1: [27, 1, 19][12, 47, 42][32]
#5: [21, 45, 50][3, 11, 42][32]
#7: [14, 50, 27][12, 47, 42][23]
Dậu:
#1: [2, 40, 31][22, 46, 49][32]
#3: [36, 17, 54][49, 12, 46][32]
#5: [6, 10, 39][11, 8, 24][32]
```


      Cell In[29], line 1
        Mão:54	26 / 47 16
              	^
    SyntaxError: invalid syntax
    



```python
import numpy as np
import pandas as pd
import seaborn as sns
from matplotlib import pyplot as plt

df = pd.read_csv(r"C:\Python311\workspaces\P6B55.csv")
latest_date = '2024-02-06'


# Xác định độ lệch chuẩn bằng hàm df.describe().T
stats = df.describe().T

print(stats)

```


```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
import seaborn as sns

# Đọc dữ liệu từ tệp CSV
df = pd.read_csv(r"C:\Python311\workspaces\Detail_P7B55.csv")
latest_date = '2024-02-13'

# Chuyển đổi trường Date thành kiểu dữ liệu ngày
df['Date'] = pd.to_datetime(df['Date'], dayfirst=True)

# Tạo biểu đồ đường cho mỗi mảng và mỗi ngày
for array in range(1, 8):
    array_name = 's' + str(array)
    plt.plot(df['Date'], df[array_name], label=f'Array {array_name}')

# Cấu hình biểu đồ
plt.xlabel('Ngày')
plt.ylabel('Giá trị')
plt.title('Sự thay đổi của các giá trị theo ngày')
plt.legend()
plt.xticks(rotation=90)

# Hiển thị biểu đồ
plt.show()
```


```python
import pandas as pd
from sklearn.linear_model import LogisticRegression

# Đọc dữ liệu từ file CSV
df = pd.read_csv(r"C:\Python311\workspaces\p7b55_s1.csv")

# Chọn các cột cần sử dụng cho việc dự báo
features = ['S55']
target = ['id']

# Xây dựng mô hình hồi quy logistic
model = LogisticRegression()
model.fit(df[features], df[target])

# Dự báo khả năng S1 tăng lên 106 hoặc 107 cho các ngày tiếp theo
future_dates = ['65', '66','67','68']
X_future = pd.DataFrame({'S55': [108,109,110,111]})

predictions = model.predict(X_future)

# In kết quả dự báo
for date, prediction in zip(future_dates, predictions):
    print(f'Ngày {date}: Khả năng S55 tăng lên {prediction}')
```

<h2><b>6. Hàm nâng cao Quadratic Comparison Method - QCM với ma trận giá trị chữ nhật</b></h2>


```python
import pandas as pd
import matplotlib.pyplot as plt

def qcm_rectangle(matrix):
    ratings = []
    colors = []
    
    for i in range(2, matrix.shape[1]):
        rating = 0
        for j in range(2, matrix.shape[1]):
            if i == j:
                continue
            
            if matrix.iloc[:, i].sum() > matrix.iloc[:, j].sum():
                rating += 1
            elif matrix.iloc[:, i].sum() < matrix.iloc[:, j].sum():
                rating -= 1
        
        ratings.append(rating)
        
        if rating > 0:
            colors.append('green')
        elif rating < 0:
            colors.append('red')
        else:
            colors.append('gray')
    
    return ratings, colors

# Đọc dữ liệu từ file CSV vào DataFrame
df = pd.read_csv(r"C:\Python311\workspaces\p7b55_s1.csv")

# Gọi hàm QCM và lưu kết quả vào biến ratings và colors
ratings, colors = qcm_rectangle(df)

# Vẽ biểu đồ
plt.figure(figsize=(10, 6))
plt.bar(range(1, 56), ratings, color=colors)
plt.xlabel('Số')
plt.ylabel('Rating')
plt.title('Biểu đồ rating của các số từ S1 đến S55')
plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images1/output_52_0.png)
    


<b>Chú thích:</b>
- <b>Cột màu xanh lớn hơn 0:</b> Điều này biểu thị rằng các số hạng có mức độ biến đổi cao hơn so với các số hạng khác. 
      Nó có thể được coi là một rating biến động khó lường, vì những số hạng này có xu hướng thay đổi nhiều trong thời gian. 
      Khi một số hạng có rating dương lớn, điều này có thể đồng nghĩa với việc rủi ro cũng lớn do tính biến động cao của chúng.
- <b>Cột biểu đồ âm, nhỏ hơn 0:</b> Điều này chỉ ra rằng các số hạng có mức độ biến đổi thấp hơn so với các số hạng khác. 
      Rating biến động ít, cho thấy sự ổn định và ít biến thiên trong các số hạng này. 
      Khi một số hạng có rating âm, có thể hiểu là rủi ro cũng ít hơn do tính biến động thấp.
- <b>Cột biểu đồ = 0:</b>Cột biểu đồ = 0: Đây là trường hợp khi các số hạng có mức độ biến đổi trung bình và có sự kiểm soát được.  Đây là trường hợp khi các số hạng có mức độ biến đổi trung bình và có sự kiểm soát được. 
      Rating bằng 0 cho thấy tính ổn định với sự cân bằng giữa các số hạng.
<b>Tóm lại: biểu đồ QCM ma trận chữ nhật</b> giúp chúng ta đánh giá mức độ biến động của các số hạng trong ma trận.
      - Các cột màu xanh lớn hơn 0 biểu thị cho biến động cao và rủi ro lớn, 
       trong khi các cột màu đỏ nhỏ hơn 0 biểu thị cho biến động thấp và rủi ro ít. 
      - Cột có rating bằng 0 thể hiện sự ổn định và kiểm soát được của số hạng.
