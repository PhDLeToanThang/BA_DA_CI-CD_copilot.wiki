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
df = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
pd.set_option("display.max_columns",60)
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
      <th>S01</th>
      <th>S02</th>
      <th>S03</th>
      <th>S04</th>
      <th>S05</th>
      <th>S06</th>
      <th>S07</th>
      <th>S08</th>
      <th>S09</th>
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
      <th>ST</th>
      <th>Link</th>
      <th>Type</th>
      <th>BD</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>24/9/2023</td>
      <td>151</td>
      <td>137</td>
      <td>136</td>
      <td>160</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>143</td>
      <td>140</td>
      <td>158</td>
      <td>145</td>
      <td>138</td>
      <td>151</td>
      <td>132</td>
      <td>132</td>
      <td>146</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>150</td>
      <td>143</td>
      <td>162</td>
      <td>150</td>
      <td>141</td>
      <td>152</td>
      <td>148</td>
      <td>139</td>
      <td>161</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>135</td>
      <td>162</td>
      <td>132</td>
      <td>136</td>
      <td>144</td>
      <td>149</td>
      <td>132</td>
      <td>137</td>
      <td>168</td>
      <td>140</td>
      <td>146.400000</td>
      <td>https://vietlott/vn/vi/choi/mega-6-45/thong-ke...</td>
      <td>M6B45</td>
      <td>18/07/2016</td>
    </tr>
    <tr>
      <th>1</th>
      <td>27/9/2023</td>
      <td>151</td>
      <td>137</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>144</td>
      <td>140</td>
      <td>158</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>132</td>
      <td>132</td>
      <td>146</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>151</td>
      <td>144</td>
      <td>162</td>
      <td>150</td>
      <td>141</td>
      <td>153</td>
      <td>148</td>
      <td>139</td>
      <td>163</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>144</td>
      <td>149</td>
      <td>132</td>
      <td>137</td>
      <td>168</td>
      <td>140</td>
      <td>146.670000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2</th>
      <td>29/9/2023</td>
      <td>151</td>
      <td>138</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>132</td>
      <td>132</td>
      <td>146</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>151</td>
      <td>144</td>
      <td>163</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>148</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>144</td>
      <td>149</td>
      <td>132</td>
      <td>138</td>
      <td>168</td>
      <td>140</td>
      <td>146.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>147</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>151</td>
      <td>144</td>
      <td>163</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>148</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>144</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>140</td>
      <td>146.930000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>147</td>
      <td>137</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>144</td>
      <td>151</td>
      <td>144</td>
      <td>163</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>148</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>138</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>145</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>141</td>
      <td>147.070000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>5</th>
      <td>6/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>147</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>151</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>149</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>138</td>
      <td>150</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>146</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>141</td>
      <td>147.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>6</th>
      <td>8/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>162</td>
      <td>159</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>148</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>150</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>138</td>
      <td>146</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>141</td>
      <td>147.330000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>7</th>
      <td>13/10/2023</td>
      <td>152</td>
      <td>139</td>
      <td>137</td>
      <td>162</td>
      <td>160</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>149</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>150</td>
      <td>139</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>139</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>147.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>8</th>
      <td>15/10/2023</td>
      <td>152</td>
      <td>139</td>
      <td>137</td>
      <td>163</td>
      <td>161</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>141</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>149</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>155</td>
      <td>150</td>
      <td>139</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>140</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>147.730000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>9</th>
      <td>18/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>163</td>
      <td>161</td>
      <td>158</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>149</td>
      <td>137</td>
      <td>153</td>
      <td>168</td>
      <td>146</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>165</td>
      <td>150</td>
      <td>141</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>140</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>147.870000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>10</th>
      <td>20/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>164</td>
      <td>161</td>
      <td>158</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>168</td>
      <td>146</td>
      <td>145</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>150</td>
      <td>142</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>156</td>
      <td>136</td>
      <td>164</td>
      <td>132</td>
      <td>140</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.000000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>11</th>
      <td>22/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>164</td>
      <td>161</td>
      <td>158</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>160</td>
      <td>147</td>
      <td>139</td>
      <td>153</td>
      <td>133</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>145</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>150</td>
      <td>142</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>164</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.130000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>12</th>
      <td>25/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>165</td>
      <td>161</td>
      <td>159</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>160</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>133</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>145</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>164</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.270000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>13</th>
      <td>27/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>165</td>
      <td>161</td>
      <td>159</td>
      <td>160</td>
      <td>145</td>
      <td>141</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>134</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>146</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>14</th>
      <td>29/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>161</td>
      <td>145</td>
      <td>141</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>134</td>
      <td>133</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.530000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>15</th>
      <td>1/11/2023</td>
      <td>153</td>
      <td>140</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>161</td>
      <td>145</td>
      <td>141</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>134</td>
      <td>134</td>
      <td>151</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.670000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>16</th>
      <td>3/11/2023</td>
      <td>153</td>
      <td>141</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>162</td>
      <td>145</td>
      <td>142</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>155</td>
      <td>134</td>
      <td>134</td>
      <td>151</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>153</td>
      <td>145</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>17</th>
      <td>5/11/2023</td>
      <td>154</td>
      <td>141</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>162</td>
      <td>145</td>
      <td>142</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>156</td>
      <td>134</td>
      <td>134</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>153</td>
      <td>146</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>155</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.933333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>18</th>
      <td>8/11/2023</td>
      <td>154</td>
      <td>141</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>156</td>
      <td>134</td>
      <td>134</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>156</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>149.070000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>19</th>
      <td>10/11/2023</td>
      <td>155</td>
      <td>141</td>
      <td>138</td>
      <td>166</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>162</td>
      <td>147</td>
      <td>139</td>
      <td>157</td>
      <td>135</td>
      <td>134</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>156</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>20</th>
      <td>12/11/2023</td>
      <td>155</td>
      <td>142</td>
      <td>138</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>139</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.330000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>21</th>
      <td>15/11/2023</td>
      <td>155</td>
      <td>143</td>
      <td>139</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>153</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>166</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.466667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>22</th>
      <td>17/11/2023</td>
      <td>155</td>
      <td>143</td>
      <td>139</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>154</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>148</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>153</td>
      <td>144</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>137</td>
      <td>166</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>152</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>23</th>
      <td>19/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>154</td>
      <td>137</td>
      <td>154</td>
      <td>170</td>
      <td>149</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>153</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>138</td>
      <td>157</td>
      <td>137</td>
      <td>166</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>152</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.733333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>24</th>
      <td>22/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>136</td>
      <td>154</td>
      <td>137</td>
      <td>155</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>153</td>
      <td>148</td>
      <td>166</td>
      <td>153</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>138</td>
      <td>157</td>
      <td>137</td>
      <td>167</td>
      <td>133</td>
      <td>141</td>
      <td>149</td>
      <td>152</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.866667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>25</th>
      <td>24/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>167</td>
      <td>163</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>136</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>154</td>
      <td>148</td>
      <td>166</td>
      <td>153</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>137</td>
      <td>167</td>
      <td>133</td>
      <td>141</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.000000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>26</th>
      <td>26/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>163</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>137</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>154</td>
      <td>149</td>
      <td>166</td>
      <td>154</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>133</td>
      <td>141</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.133333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>27</th>
      <td>29/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>163</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>137</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>140</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.266667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>28</th>
      <td>1/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>136</td>
      <td>137</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>148</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>141</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>29</th>
      <td>3/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>147</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>137</td>
      <td>155</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>141</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.533333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>30</th>
      <td>6/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>147</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>137</td>
      <td>155</td>
      <td>137</td>
      <td>157</td>
      <td>171</td>
      <td>151</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>154</td>
      <td>133</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.666667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>31</th>
      <td>8/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>148</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>138</td>
      <td>157</td>
      <td>171</td>
      <td>151</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>154</td>
      <td>134</td>
      <td>140</td>
      <td>170</td>
      <td>145</td>
      <td>150.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>32</th>
      <td>10/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>144</td>
      <td>165</td>
      <td>149</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>157</td>
      <td>171</td>
      <td>151</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>171</td>
      <td>145</td>
      <td>150.933333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>33</th>
      <td>13/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>141</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>164</td>
      <td>145</td>
      <td>144</td>
      <td>165</td>
      <td>150</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>157</td>
      <td>171</td>
      <td>152</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.066667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>34</th>
      <td>15/12/2023</td>
      <td>157</td>
      <td>143</td>
      <td>141</td>
      <td>168</td>
      <td>165</td>
      <td>160</td>
      <td>164</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>157</td>
      <td>171</td>
      <td>153</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>35</th>
      <td>17/12/2023</td>
      <td>157</td>
      <td>143</td>
      <td>142</td>
      <td>168</td>
      <td>165</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>142</td>
      <td>153</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.333333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>36</th>
      <td>20/12/2023</td>
      <td>157</td>
      <td>143</td>
      <td>142</td>
      <td>168</td>
      <td>166</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>139</td>
      <td>157</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.466667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>37</th>
      <td>22/12/2023</td>
      <td>157</td>
      <td>144</td>
      <td>142</td>
      <td>168</td>
      <td>166</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>158</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>140</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>135</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>38</th>
      <td>24/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>158</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>149</td>
      <td>168</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>140</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>135</td>
      <td>142</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>172</td>
      <td>145</td>
      <td>151.733333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>39</th>
      <td>27/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>159</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>150</td>
      <td>168</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>141</td>
      <td>157</td>
      <td>139</td>
      <td>167</td>
      <td>135</td>
      <td>143</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>172</td>
      <td>145</td>
      <td>151.866667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>40</th>
      <td>29/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>160</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>155</td>
      <td>150</td>
      <td>157</td>
      <td>150</td>
      <td>168</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>141</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>172</td>
      <td>145</td>
      <td>152.000000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>41</th>
      <td>31/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>139</td>
      <td>160</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>155</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>173</td>
      <td>145</td>
      <td>152.133333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>42</th>
      <td>3/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>145</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>139</td>
      <td>160</td>
      <td>139</td>
      <td>158</td>
      <td>172</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>143</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>173</td>
      <td>145</td>
      <td>152.266667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>43</th>
      <td>5/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>139</td>
      <td>161</td>
      <td>139</td>
      <td>158</td>
      <td>172</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>141</td>
      <td>173</td>
      <td>145</td>
      <td>152.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>44</th>
      <td>7/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>159</td>
      <td>172</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>141</td>
      <td>173</td>
      <td>146</td>
      <td>152.533333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>45</th>
      <td>10/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>173</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>142</td>
      <td>173</td>
      <td>146</td>
      <td>152.666667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>46</th>
      <td>12/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>173</td>
      <td>157</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>143</td>
      <td>173</td>
      <td>146</td>
      <td>152.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>47</th>
      <td>14/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>147</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>174</td>
      <td>158</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>169</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>143</td>
      <td>173</td>
      <td>146</td>
      <td>152.933333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>48</th>
      <td>17/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>147</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>158</td>
      <td>151</td>
      <td>157</td>
      <td>151</td>
      <td>169</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>141</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>144</td>
      <td>174</td>
      <td>146</td>
      <td>153.066667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>49</th>
      <td>19/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>148</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>159</td>
      <td>151</td>
      <td>157</td>
      <td>151</td>
      <td>170</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>141</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>146</td>
      <td>153.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>50</th>
      <td>21/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>148</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>160</td>
      <td>151</td>
      <td>158</td>
      <td>152</td>
      <td>170</td>
      <td>155</td>
      <td>146</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>150</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>141</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>146</td>
      <td>153.333333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>51</th>
      <td>24/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>148</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>160</td>
      <td>151</td>
      <td>158</td>
      <td>152</td>
      <td>170</td>
      <td>155</td>
      <td>146</td>
      <td>160</td>
      <td>152</td>
      <td>145</td>
      <td>167</td>
      <td>150</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>142</td>
      <td>168</td>
      <td>135</td>
      <td>146</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>147</td>
      <td>153.466667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>52</th>
      <td>26/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>152</td>
      <td>170</td>
      <td>155</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>145</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>159</td>
      <td>142</td>
      <td>168</td>
      <td>135</td>
      <td>146</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>147</td>
      <td>153.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>53</th>
      <td>28/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>146</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>159</td>
      <td>143</td>
      <td>168</td>
      <td>135</td>
      <td>146</td>
      <td>152</td>
      <td>156</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>153.755556</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>54</th>
      <td>31/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>147</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>142</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>146</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>146</td>
      <td>152</td>
      <td>157</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>153.888889</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>55</th>
      <td>2/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>147</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>143</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>147</td>
      <td>167</td>
      <td>152</td>
      <td>144</td>
      <td>154</td>
      <td>143</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>146</td>
      <td>152</td>
      <td>157</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.022222</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>56</th>
      <td>4/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>148</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>152</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>152</td>
      <td>144</td>
      <td>155</td>
      <td>143</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>147</td>
      <td>152</td>
      <td>157</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.155556</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>57</th>
      <td>7/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>148</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>161</td>
      <td>140</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>153</td>
      <td>159</td>
      <td>153</td>
      <td>171</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>152</td>
      <td>144</td>
      <td>155</td>
      <td>143</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>152</td>
      <td>157</td>
      <td>137</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.288889</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>58</th>
      <td>11/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>167</td>
      <td>149</td>
      <td>148</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>161</td>
      <td>140</td>
      <td>161</td>
      <td>176</td>
      <td>160</td>
      <td>153</td>
      <td>159</td>
      <td>153</td>
      <td>171</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>153</td>
      <td>144</td>
      <td>156</td>
      <td>143</td>
      <td>161</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>152</td>
      <td>158</td>
      <td>137</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.422222</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>59</th>
      <td>14/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>167</td>
      <td>150</td>
      <td>149</td>
      <td>168</td>
      <td>155</td>
      <td>144</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>161</td>
      <td>140</td>
      <td>161</td>
      <td>176</td>
      <td>160</td>
      <td>153</td>
      <td>159</td>
      <td>153</td>
      <td>171</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>153</td>
      <td>144</td>
      <td>156</td>
      <td>143</td>
      <td>161</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>153</td>
      <td>158</td>
      <td>137</td>
      <td>146</td>
      <td>176</td>
      <td>147</td>
      <td>154.555556</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>60</th>
      <td>16/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>161</td>
      <td>167</td>
      <td>150</td>
      <td>149</td>
      <td>169</td>
      <td>155</td>
      <td>144</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>162</td>
      <td>140</td>
      <td>161</td>
      <td>176</td>
      <td>161</td>
      <td>153</td>
      <td>159</td>
      <td>153</td>
      <td>171</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>153</td>
      <td>144</td>
      <td>156</td>
      <td>143</td>
      <td>161</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>154</td>
      <td>158</td>
      <td>138</td>
      <td>146</td>
      <td>176</td>
      <td>147</td>
      <td>154.688889</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>61</th>
      <td>18/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>168</td>
      <td>161</td>
      <td>167</td>
      <td>150</td>
      <td>149</td>
      <td>169</td>
      <td>155</td>
      <td>144</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>162</td>
      <td>140</td>
      <td>161</td>
      <td>177</td>
      <td>162</td>
      <td>154</td>
      <td>159</td>
      <td>153</td>
      <td>172</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>153</td>
      <td>144</td>
      <td>156</td>
      <td>143</td>
      <td>161</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>155</td>
      <td>158</td>
      <td>138</td>
      <td>146</td>
      <td>176</td>
      <td>147</td>
      <td>154.822222</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>62</th>
      <td>21/2/2024</td>
      <td>159</td>
      <td>147</td>
      <td>144</td>
      <td>169</td>
      <td>168</td>
      <td>161</td>
      <td>167</td>
      <td>151</td>
      <td>149</td>
      <td>169</td>
      <td>155</td>
      <td>144</td>
      <td>158</td>
      <td>142</td>
      <td>144</td>
      <td>162</td>
      <td>140</td>
      <td>161</td>
      <td>178</td>
      <td>162</td>
      <td>154</td>
      <td>159</td>
      <td>153</td>
      <td>173</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>153</td>
      <td>144</td>
      <td>156</td>
      <td>143</td>
      <td>161</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>155</td>
      <td>158</td>
      <td>139</td>
      <td>146</td>
      <td>176</td>
      <td>147</td>
      <td>154.955556</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>63</th>
      <td>23/2/2024</td>
      <td>159</td>
      <td>147</td>
      <td>144</td>
      <td>170</td>
      <td>168</td>
      <td>161</td>
      <td>167</td>
      <td>151</td>
      <td>149</td>
      <td>169</td>
      <td>155</td>
      <td>144</td>
      <td>158</td>
      <td>142</td>
      <td>144</td>
      <td>162</td>
      <td>141</td>
      <td>161</td>
      <td>179</td>
      <td>162</td>
      <td>154</td>
      <td>159</td>
      <td>153</td>
      <td>173</td>
      <td>157</td>
      <td>146</td>
      <td>162</td>
      <td>153</td>
      <td>148</td>
      <td>167</td>
      <td>153</td>
      <td>144</td>
      <td>156</td>
      <td>143</td>
      <td>161</td>
      <td>144</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>155</td>
      <td>158</td>
      <td>139</td>
      <td>146</td>
      <td>176</td>
      <td>147</td>
      <td>155.088889</td>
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
daterange = pd.date_range(start='9/24/2023', end=df.loc[:, 'Date'].iloc[-1], freq='D')
formatted_date = daterange.strftime('%d/%m/%Y')
# Thay thế ngày cuối cùng bằng ngày trong DataFrame df
print(formatted_date)
```

    Date range of gold from - 2023-09-24 00:00:00 to 2024-02-23 00:00:00
    Index(['24/09/2023', '25/09/2023', '26/09/2023', '27/09/2023', '28/09/2023',
           '29/09/2023', '30/09/2023', '01/10/2023', '02/10/2023', '03/10/2023',
           ...
           '14/02/2024', '15/02/2024', '16/02/2024', '17/02/2024', '18/02/2024',
           '19/02/2024', '20/02/2024', '21/02/2024', '22/02/2024', '23/02/2024'],
          dtype='object', length=153)
    

<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.1. Hàm chống trùng lặp dữ liệu</b>


```python
df = df.drop_duplicates()
df.shape
```




    (64, 50)



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.2. Hàm matplotlib.pyplot vẽ biểu đồ kiểm tra tính logic của dữ liệu</b>


```python
import pandas as pd
import matplotlib.pyplot as plt

# Đọc dữ liệu từ file csv
data = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
# Thiết lập kích thước biểu đồ
plt.figure(figsize=(10, 6))

# Vẽ các đường line từ S01 đến S45
for column in data.columns[1:46]:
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


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_9_0.png)
    


<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.3. Hàm describe() tính toán các chỉ số max, min, 25% tối thiểu, 50% trung bình, 75% hiệu suất để kiểm tra tính hợp lệ của dữ liệu</b>


```python
round(df.describe(),2)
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
      <th>S01</th>
      <th>S02</th>
      <th>S03</th>
      <th>S04</th>
      <th>S05</th>
      <th>S06</th>
      <th>S07</th>
      <th>S08</th>
      <th>S09</th>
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
      <th>ST</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>64</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.0</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
      <td>64.00</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>2023-12-09 03:00:00</td>
      <td>155.75</td>
      <td>143.02</td>
      <td>140.48</td>
      <td>166.73</td>
      <td>164.08</td>
      <td>159.47</td>
      <td>163.08</td>
      <td>146.14</td>
      <td>143.73</td>
      <td>164.08</td>
      <td>149.55</td>
      <td>141.00</td>
      <td>156.14</td>
      <td>136.84</td>
      <td>137.38</td>
      <td>155.5</td>
      <td>138.08</td>
      <td>156.44</td>
      <td>171.36</td>
      <td>152.27</td>
      <td>148.44</td>
      <td>155.05</td>
      <td>148.56</td>
      <td>167.27</td>
      <td>153.44</td>
      <td>144.16</td>
      <td>157.48</td>
      <td>151.09</td>
      <td>142.34</td>
      <td>165.70</td>
      <td>147.64</td>
      <td>140.98</td>
      <td>152.55</td>
      <td>139.44</td>
      <td>157.64</td>
      <td>138.58</td>
      <td>166.30</td>
      <td>133.91</td>
      <td>142.34</td>
      <td>149.88</td>
      <td>153.48</td>
      <td>133.84</td>
      <td>141.08</td>
      <td>171.50</td>
      <td>144.62</td>
      <td>150.85</td>
    </tr>
    <tr>
      <th>min</th>
      <td>2023-09-24 00:00:00</td>
      <td>151.00</td>
      <td>137.00</td>
      <td>136.00</td>
      <td>160.00</td>
      <td>159.00</td>
      <td>158.00</td>
      <td>157.00</td>
      <td>143.00</td>
      <td>140.00</td>
      <td>158.00</td>
      <td>145.00</td>
      <td>138.00</td>
      <td>151.00</td>
      <td>132.00</td>
      <td>132.00</td>
      <td>146.0</td>
      <td>136.00</td>
      <td>151.00</td>
      <td>167.00</td>
      <td>145.00</td>
      <td>143.00</td>
      <td>150.00</td>
      <td>143.00</td>
      <td>162.00</td>
      <td>150.00</td>
      <td>141.00</td>
      <td>152.00</td>
      <td>148.00</td>
      <td>139.00</td>
      <td>161.00</td>
      <td>144.00</td>
      <td>137.00</td>
      <td>149.00</td>
      <td>136.00</td>
      <td>156.00</td>
      <td>135.00</td>
      <td>162.00</td>
      <td>132.00</td>
      <td>136.00</td>
      <td>144.00</td>
      <td>149.00</td>
      <td>132.00</td>
      <td>137.00</td>
      <td>168.00</td>
      <td>140.00</td>
      <td>146.40</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>2023-11-02 12:00:00</td>
      <td>153.00</td>
      <td>140.75</td>
      <td>138.00</td>
      <td>165.00</td>
      <td>162.00</td>
      <td>159.00</td>
      <td>161.75</td>
      <td>145.00</td>
      <td>141.75</td>
      <td>161.00</td>
      <td>147.00</td>
      <td>139.00</td>
      <td>154.75</td>
      <td>134.00</td>
      <td>134.00</td>
      <td>151.0</td>
      <td>137.00</td>
      <td>153.00</td>
      <td>169.00</td>
      <td>146.00</td>
      <td>147.00</td>
      <td>152.75</td>
      <td>145.00</td>
      <td>166.00</td>
      <td>151.00</td>
      <td>143.00</td>
      <td>155.00</td>
      <td>151.00</td>
      <td>140.00</td>
      <td>165.00</td>
      <td>145.00</td>
      <td>139.00</td>
      <td>151.00</td>
      <td>137.00</td>
      <td>157.00</td>
      <td>136.00</td>
      <td>165.00</td>
      <td>132.75</td>
      <td>140.00</td>
      <td>149.00</td>
      <td>151.00</td>
      <td>132.00</td>
      <td>139.00</td>
      <td>169.00</td>
      <td>144.00</td>
      <td>148.77</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>2023-12-09 00:00:00</td>
      <td>156.00</td>
      <td>143.00</td>
      <td>140.00</td>
      <td>168.00</td>
      <td>164.00</td>
      <td>160.00</td>
      <td>163.00</td>
      <td>145.00</td>
      <td>143.50</td>
      <td>164.50</td>
      <td>148.50</td>
      <td>141.00</td>
      <td>157.00</td>
      <td>137.00</td>
      <td>138.00</td>
      <td>156.0</td>
      <td>138.50</td>
      <td>157.00</td>
      <td>171.00</td>
      <td>151.00</td>
      <td>149.00</td>
      <td>155.00</td>
      <td>149.00</td>
      <td>167.00</td>
      <td>154.00</td>
      <td>145.00</td>
      <td>158.00</td>
      <td>151.00</td>
      <td>142.00</td>
      <td>166.00</td>
      <td>147.00</td>
      <td>142.00</td>
      <td>152.00</td>
      <td>139.00</td>
      <td>157.00</td>
      <td>138.00</td>
      <td>167.00</td>
      <td>134.00</td>
      <td>142.00</td>
      <td>149.00</td>
      <td>154.50</td>
      <td>134.00</td>
      <td>140.00</td>
      <td>170.50</td>
      <td>145.00</td>
      <td>150.87</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>2024-01-14 18:00:00</td>
      <td>158.00</td>
      <td>146.00</td>
      <td>143.00</td>
      <td>169.00</td>
      <td>167.00</td>
      <td>160.00</td>
      <td>165.00</td>
      <td>147.00</td>
      <td>146.00</td>
      <td>168.00</td>
      <td>152.00</td>
      <td>143.00</td>
      <td>158.00</td>
      <td>140.25</td>
      <td>140.00</td>
      <td>161.0</td>
      <td>139.00</td>
      <td>160.00</td>
      <td>174.25</td>
      <td>158.00</td>
      <td>150.25</td>
      <td>157.00</td>
      <td>151.00</td>
      <td>169.00</td>
      <td>155.00</td>
      <td>145.00</td>
      <td>159.00</td>
      <td>152.00</td>
      <td>145.00</td>
      <td>166.00</td>
      <td>149.00</td>
      <td>143.00</td>
      <td>154.00</td>
      <td>142.00</td>
      <td>158.00</td>
      <td>140.25</td>
      <td>168.00</td>
      <td>135.00</td>
      <td>145.00</td>
      <td>152.00</td>
      <td>155.00</td>
      <td>136.00</td>
      <td>143.25</td>
      <td>173.25</td>
      <td>146.00</td>
      <td>152.97</td>
    </tr>
    <tr>
      <th>max</th>
      <td>2024-02-23 00:00:00</td>
      <td>159.00</td>
      <td>147.00</td>
      <td>144.00</td>
      <td>170.00</td>
      <td>168.00</td>
      <td>161.00</td>
      <td>167.00</td>
      <td>151.00</td>
      <td>149.00</td>
      <td>169.00</td>
      <td>155.00</td>
      <td>144.00</td>
      <td>158.00</td>
      <td>142.00</td>
      <td>144.00</td>
      <td>162.0</td>
      <td>141.00</td>
      <td>161.00</td>
      <td>179.00</td>
      <td>162.00</td>
      <td>154.00</td>
      <td>159.00</td>
      <td>153.00</td>
      <td>173.00</td>
      <td>157.00</td>
      <td>146.00</td>
      <td>162.00</td>
      <td>153.00</td>
      <td>148.00</td>
      <td>167.00</td>
      <td>153.00</td>
      <td>144.00</td>
      <td>156.00</td>
      <td>143.00</td>
      <td>161.00</td>
      <td>144.00</td>
      <td>168.00</td>
      <td>136.00</td>
      <td>148.00</td>
      <td>155.00</td>
      <td>158.00</td>
      <td>139.00</td>
      <td>146.00</td>
      <td>176.00</td>
      <td>147.00</td>
      <td>155.09</td>
    </tr>
    <tr>
      <th>std</th>
      <td>NaN</td>
      <td>2.77</td>
      <td>2.75</td>
      <td>2.67</td>
      <td>2.69</td>
      <td>2.97</td>
      <td>0.87</td>
      <td>3.03</td>
      <td>1.88</td>
      <td>2.76</td>
      <td>3.63</td>
      <td>3.13</td>
      <td>1.81</td>
      <td>2.33</td>
      <td>3.41</td>
      <td>4.05</td>
      <td>5.2</td>
      <td>1.26</td>
      <td>3.30</td>
      <td>3.18</td>
      <td>5.89</td>
      <td>3.03</td>
      <td>2.78</td>
      <td>3.29</td>
      <td>2.52</td>
      <td>2.29</td>
      <td>1.75</td>
      <td>2.42</td>
      <td>1.20</td>
      <td>3.04</td>
      <td>1.09</td>
      <td>2.82</td>
      <td>2.43</td>
      <td>1.85</td>
      <td>2.53</td>
      <td>1.47</td>
      <td>2.65</td>
      <td>1.88</td>
      <td>1.44</td>
      <td>3.27</td>
      <td>2.55</td>
      <td>2.72</td>
      <td>2.08</td>
      <td>2.86</td>
      <td>2.64</td>
      <td>1.94</td>
      <td>2.51</td>
    </tr>
  </tbody>
</table>
</div>



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.4. Hàm columns kiểm tra xác định tên Trường dữ liệu </b>


```python
df.columns
```




    Index(['Date', 'S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08', 'S09',
           'S10', 'S11', 'S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19',
           'S20', 'S21', 'S22', 'S23', 'S24', 'S25', 'S26', 'S27', 'S28', 'S29',
           'S30', 'S31', 'S32', 'S33', 'S34', 'S35', 'S36', 'S37', 'S38', 'S39',
           'S40', 'S41', 'S42', 'S43', 'S44', 'S45', 'ST', 'Link', 'Type', 'BD'],
          dtype='object')



<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.5. Hàm info() kiểm tra phân loại Kiểu dữ liệu non-null, dtypes: datetime64[ns](1), float64(1), int64(55), object(3)</b>


```python
df.info()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 64 entries, 0 to 63
    Data columns (total 50 columns):
     #   Column  Non-Null Count  Dtype         
    ---  ------  --------------  -----         
     0   Date    64 non-null     datetime64[ns]
     1   S01     64 non-null     int64         
     2   S02     64 non-null     int64         
     3   S03     64 non-null     int64         
     4   S04     64 non-null     int64         
     5   S05     64 non-null     int64         
     6   S06     64 non-null     int64         
     7   S07     64 non-null     int64         
     8   S08     64 non-null     int64         
     9   S09     64 non-null     int64         
     10  S10     64 non-null     int64         
     11  S11     64 non-null     int64         
     12  S12     64 non-null     int64         
     13  S13     64 non-null     int64         
     14  S14     64 non-null     int64         
     15  S15     64 non-null     int64         
     16  S16     64 non-null     int64         
     17  S17     64 non-null     int64         
     18  S18     64 non-null     int64         
     19  S19     64 non-null     int64         
     20  S20     64 non-null     int64         
     21  S21     64 non-null     int64         
     22  S22     64 non-null     int64         
     23  S23     64 non-null     int64         
     24  S24     64 non-null     int64         
     25  S25     64 non-null     int64         
     26  S26     64 non-null     int64         
     27  S27     64 non-null     int64         
     28  S28     64 non-null     int64         
     29  S29     64 non-null     int64         
     30  S30     64 non-null     int64         
     31  S31     64 non-null     int64         
     32  S32     64 non-null     int64         
     33  S33     64 non-null     int64         
     34  S34     64 non-null     int64         
     35  S35     64 non-null     int64         
     36  S36     64 non-null     int64         
     37  S37     64 non-null     int64         
     38  S38     64 non-null     int64         
     39  S39     64 non-null     int64         
     40  S40     64 non-null     int64         
     41  S41     64 non-null     int64         
     42  S42     64 non-null     int64         
     43  S43     64 non-null     int64         
     44  S44     64 non-null     int64         
     45  S45     64 non-null     int64         
     46  ST      64 non-null     float64       
     47  Link    1 non-null      object        
     48  Type    1 non-null      object        
     49  BD      1 non-null      object        
    dtypes: datetime64[ns](1), float64(1), int64(45), object(3)
    memory usage: 25.1+ KB
    

<h2><b>3. Các Hàm thủ tục Kiểm tra Dữ liệu --> Validate and Cleaning Data</b></h2>
<b>3.6. Hàm .isnull().sum() kiểm tra các giá trị supervisor nhập vào thiếu/đủ/thừa giá trị</b>


```python
df.isnull().sum()
```




    Date     0
    S01      0
    S02      0
    S03      0
    S04      0
    S05      0
    S06      0
    S07      0
    S08      0
    S09      0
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
    ST       0
    Link    63
    Type    63
    BD      63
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
      <th>S01</th>
      <th>S02</th>
      <th>S03</th>
      <th>S04</th>
      <th>S05</th>
      <th>S06</th>
      <th>S07</th>
      <th>S08</th>
      <th>S09</th>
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
      <td>True</td>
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
      <td>True</td>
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
      <td>True</td>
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
      <td>True</td>
      <td>True</td>
      <td>True</td>
    </tr>
    <tr>
      <th>63</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
      <td>False</td>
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
#EDA --> Explorer Data Analysis:
import pandas as pd

# Đặt display.max_rows thành một số lớn hơn số hàng trong DataFrame
pd.set_option("display.max_rows", df.shape[0] + 1)
pd.set_option("display.max_columns", 60)

# Hiển thị mô tả thống kê với tất cả các hàng giá trị
#df.describe()
round(df.describe().T,2)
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
      <td>64</td>
      <td>2023-12-09 03:00:00</td>
      <td>2023-09-24 00:00:00</td>
      <td>2023-11-02 12:00:00</td>
      <td>2023-12-09 00:00:00</td>
      <td>2024-01-14 18:00:00</td>
      <td>2024-02-23 00:00:00</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>S01</th>
      <td>64.0</td>
      <td>155.75</td>
      <td>151.0</td>
      <td>153.0</td>
      <td>156.0</td>
      <td>158.0</td>
      <td>159.0</td>
      <td>2.766007</td>
    </tr>
    <tr>
      <th>S02</th>
      <td>64.0</td>
      <td>143.015625</td>
      <td>137.0</td>
      <td>140.75</td>
      <td>143.0</td>
      <td>146.0</td>
      <td>147.0</td>
      <td>2.751578</td>
    </tr>
    <tr>
      <th>S03</th>
      <td>64.0</td>
      <td>140.484375</td>
      <td>136.0</td>
      <td>138.0</td>
      <td>140.0</td>
      <td>143.0</td>
      <td>144.0</td>
      <td>2.66662</td>
    </tr>
    <tr>
      <th>S04</th>
      <td>64.0</td>
      <td>166.734375</td>
      <td>160.0</td>
      <td>165.0</td>
      <td>168.0</td>
      <td>169.0</td>
      <td>170.0</td>
      <td>2.691799</td>
    </tr>
    <tr>
      <th>S05</th>
      <td>64.0</td>
      <td>164.078125</td>
      <td>159.0</td>
      <td>162.0</td>
      <td>164.0</td>
      <td>167.0</td>
      <td>168.0</td>
      <td>2.972384</td>
    </tr>
    <tr>
      <th>S06</th>
      <td>64.0</td>
      <td>159.46875</td>
      <td>158.0</td>
      <td>159.0</td>
      <td>160.0</td>
      <td>160.0</td>
      <td>161.0</td>
      <td>0.872303</td>
    </tr>
    <tr>
      <th>S07</th>
      <td>64.0</td>
      <td>163.078125</td>
      <td>157.0</td>
      <td>161.75</td>
      <td>163.0</td>
      <td>165.0</td>
      <td>167.0</td>
      <td>3.025315</td>
    </tr>
    <tr>
      <th>S08</th>
      <td>64.0</td>
      <td>146.140625</td>
      <td>143.0</td>
      <td>145.0</td>
      <td>145.0</td>
      <td>147.0</td>
      <td>151.0</td>
      <td>1.8845</td>
    </tr>
    <tr>
      <th>S09</th>
      <td>64.0</td>
      <td>143.734375</td>
      <td>140.0</td>
      <td>141.75</td>
      <td>143.5</td>
      <td>146.0</td>
      <td>149.0</td>
      <td>2.761655</td>
    </tr>
    <tr>
      <th>S10</th>
      <td>64.0</td>
      <td>164.078125</td>
      <td>158.0</td>
      <td>161.0</td>
      <td>164.5</td>
      <td>168.0</td>
      <td>169.0</td>
      <td>3.626642</td>
    </tr>
    <tr>
      <th>S11</th>
      <td>64.0</td>
      <td>149.546875</td>
      <td>145.0</td>
      <td>147.0</td>
      <td>148.5</td>
      <td>152.0</td>
      <td>155.0</td>
      <td>3.126587</td>
    </tr>
    <tr>
      <th>S12</th>
      <td>64.0</td>
      <td>141.0</td>
      <td>138.0</td>
      <td>139.0</td>
      <td>141.0</td>
      <td>143.0</td>
      <td>144.0</td>
      <td>1.80827</td>
    </tr>
    <tr>
      <th>S13</th>
      <td>64.0</td>
      <td>156.140625</td>
      <td>151.0</td>
      <td>154.75</td>
      <td>157.0</td>
      <td>158.0</td>
      <td>158.0</td>
      <td>2.329025</td>
    </tr>
    <tr>
      <th>S14</th>
      <td>64.0</td>
      <td>136.84375</td>
      <td>132.0</td>
      <td>134.0</td>
      <td>137.0</td>
      <td>140.25</td>
      <td>142.0</td>
      <td>3.409691</td>
    </tr>
    <tr>
      <th>S15</th>
      <td>64.0</td>
      <td>137.375</td>
      <td>132.0</td>
      <td>134.0</td>
      <td>138.0</td>
      <td>140.0</td>
      <td>144.0</td>
      <td>4.053217</td>
    </tr>
    <tr>
      <th>S16</th>
      <td>64.0</td>
      <td>155.5</td>
      <td>146.0</td>
      <td>151.0</td>
      <td>156.0</td>
      <td>161.0</td>
      <td>162.0</td>
      <td>5.203784</td>
    </tr>
    <tr>
      <th>S17</th>
      <td>64.0</td>
      <td>138.078125</td>
      <td>136.0</td>
      <td>137.0</td>
      <td>138.5</td>
      <td>139.0</td>
      <td>141.0</td>
      <td>1.263714</td>
    </tr>
    <tr>
      <th>S18</th>
      <td>64.0</td>
      <td>156.4375</td>
      <td>151.0</td>
      <td>153.0</td>
      <td>157.0</td>
      <td>160.0</td>
      <td>161.0</td>
      <td>3.29923</td>
    </tr>
    <tr>
      <th>S19</th>
      <td>64.0</td>
      <td>171.359375</td>
      <td>167.0</td>
      <td>169.0</td>
      <td>171.0</td>
      <td>174.25</td>
      <td>179.0</td>
      <td>3.184123</td>
    </tr>
    <tr>
      <th>S20</th>
      <td>64.0</td>
      <td>152.265625</td>
      <td>145.0</td>
      <td>146.0</td>
      <td>151.0</td>
      <td>158.0</td>
      <td>162.0</td>
      <td>5.885797</td>
    </tr>
    <tr>
      <th>S21</th>
      <td>64.0</td>
      <td>148.4375</td>
      <td>143.0</td>
      <td>147.0</td>
      <td>149.0</td>
      <td>150.25</td>
      <td>154.0</td>
      <td>3.033543</td>
    </tr>
    <tr>
      <th>S22</th>
      <td>64.0</td>
      <td>155.046875</td>
      <td>150.0</td>
      <td>152.75</td>
      <td>155.0</td>
      <td>157.0</td>
      <td>159.0</td>
      <td>2.779915</td>
    </tr>
    <tr>
      <th>S23</th>
      <td>64.0</td>
      <td>148.5625</td>
      <td>143.0</td>
      <td>145.0</td>
      <td>149.0</td>
      <td>151.0</td>
      <td>153.0</td>
      <td>3.289594</td>
    </tr>
    <tr>
      <th>S24</th>
      <td>64.0</td>
      <td>167.265625</td>
      <td>162.0</td>
      <td>166.0</td>
      <td>167.0</td>
      <td>169.0</td>
      <td>173.0</td>
      <td>2.521288</td>
    </tr>
    <tr>
      <th>S25</th>
      <td>64.0</td>
      <td>153.4375</td>
      <td>150.0</td>
      <td>151.0</td>
      <td>154.0</td>
      <td>155.0</td>
      <td>157.0</td>
      <td>2.294749</td>
    </tr>
    <tr>
      <th>S26</th>
      <td>64.0</td>
      <td>144.15625</td>
      <td>141.0</td>
      <td>143.0</td>
      <td>145.0</td>
      <td>145.0</td>
      <td>146.0</td>
      <td>1.747731</td>
    </tr>
    <tr>
      <th>S27</th>
      <td>64.0</td>
      <td>157.484375</td>
      <td>152.0</td>
      <td>155.0</td>
      <td>158.0</td>
      <td>159.0</td>
      <td>162.0</td>
      <td>2.423379</td>
    </tr>
    <tr>
      <th>S28</th>
      <td>64.0</td>
      <td>151.09375</td>
      <td>148.0</td>
      <td>151.0</td>
      <td>151.0</td>
      <td>152.0</td>
      <td>153.0</td>
      <td>1.204736</td>
    </tr>
    <tr>
      <th>S29</th>
      <td>64.0</td>
      <td>142.34375</td>
      <td>139.0</td>
      <td>140.0</td>
      <td>142.0</td>
      <td>145.0</td>
      <td>148.0</td>
      <td>3.035341</td>
    </tr>
    <tr>
      <th>S30</th>
      <td>64.0</td>
      <td>165.703125</td>
      <td>161.0</td>
      <td>165.0</td>
      <td>166.0</td>
      <td>166.0</td>
      <td>167.0</td>
      <td>1.0937</td>
    </tr>
    <tr>
      <th>S31</th>
      <td>64.0</td>
      <td>147.640625</td>
      <td>144.0</td>
      <td>145.0</td>
      <td>147.0</td>
      <td>149.0</td>
      <td>153.0</td>
      <td>2.819249</td>
    </tr>
    <tr>
      <th>S32</th>
      <td>64.0</td>
      <td>140.984375</td>
      <td>137.0</td>
      <td>139.0</td>
      <td>142.0</td>
      <td>143.0</td>
      <td>144.0</td>
      <td>2.426652</td>
    </tr>
    <tr>
      <th>S33</th>
      <td>64.0</td>
      <td>152.546875</td>
      <td>149.0</td>
      <td>151.0</td>
      <td>152.0</td>
      <td>154.0</td>
      <td>156.0</td>
      <td>1.851037</td>
    </tr>
    <tr>
      <th>S34</th>
      <td>64.0</td>
      <td>139.4375</td>
      <td>136.0</td>
      <td>137.0</td>
      <td>139.0</td>
      <td>142.0</td>
      <td>143.0</td>
      <td>2.525269</td>
    </tr>
    <tr>
      <th>S35</th>
      <td>64.0</td>
      <td>157.640625</td>
      <td>156.0</td>
      <td>157.0</td>
      <td>157.0</td>
      <td>158.0</td>
      <td>161.0</td>
      <td>1.473223</td>
    </tr>
    <tr>
      <th>S36</th>
      <td>64.0</td>
      <td>138.578125</td>
      <td>135.0</td>
      <td>136.0</td>
      <td>138.0</td>
      <td>140.25</td>
      <td>144.0</td>
      <td>2.647579</td>
    </tr>
    <tr>
      <th>S37</th>
      <td>64.0</td>
      <td>166.296875</td>
      <td>162.0</td>
      <td>165.0</td>
      <td>167.0</td>
      <td>168.0</td>
      <td>168.0</td>
      <td>1.88292</td>
    </tr>
    <tr>
      <th>S38</th>
      <td>64.0</td>
      <td>133.90625</td>
      <td>132.0</td>
      <td>132.75</td>
      <td>134.0</td>
      <td>135.0</td>
      <td>136.0</td>
      <td>1.444406</td>
    </tr>
    <tr>
      <th>S39</th>
      <td>64.0</td>
      <td>142.34375</td>
      <td>136.0</td>
      <td>140.0</td>
      <td>142.0</td>
      <td>145.0</td>
      <td>148.0</td>
      <td>3.267049</td>
    </tr>
    <tr>
      <th>S40</th>
      <td>64.0</td>
      <td>149.875</td>
      <td>144.0</td>
      <td>149.0</td>
      <td>149.0</td>
      <td>152.0</td>
      <td>155.0</td>
      <td>2.554175</td>
    </tr>
    <tr>
      <th>S41</th>
      <td>64.0</td>
      <td>153.484375</td>
      <td>149.0</td>
      <td>151.0</td>
      <td>154.5</td>
      <td>155.0</td>
      <td>158.0</td>
      <td>2.719665</td>
    </tr>
    <tr>
      <th>S42</th>
      <td>64.0</td>
      <td>133.84375</td>
      <td>132.0</td>
      <td>132.0</td>
      <td>134.0</td>
      <td>136.0</td>
      <td>139.0</td>
      <td>2.07952</td>
    </tr>
    <tr>
      <th>S43</th>
      <td>64.0</td>
      <td>141.078125</td>
      <td>137.0</td>
      <td>139.0</td>
      <td>140.0</td>
      <td>143.25</td>
      <td>146.0</td>
      <td>2.86359</td>
    </tr>
    <tr>
      <th>S44</th>
      <td>64.0</td>
      <td>171.5</td>
      <td>168.0</td>
      <td>169.0</td>
      <td>170.5</td>
      <td>173.25</td>
      <td>176.0</td>
      <td>2.636737</td>
    </tr>
    <tr>
      <th>S45</th>
      <td>64.0</td>
      <td>144.625</td>
      <td>140.0</td>
      <td>144.0</td>
      <td>145.0</td>
      <td>146.0</td>
      <td>147.0</td>
      <td>1.939563</td>
    </tr>
    <tr>
      <th>ST</th>
      <td>64.0</td>
      <td>150.853819</td>
      <td>146.4</td>
      <td>148.7675</td>
      <td>150.866667</td>
      <td>152.966667</td>
      <td>155.088889</td>
      <td>2.514648</td>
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
      <td>1</td>
      <td>1</td>
      <td>1</td>
    </tr>
    <tr>
      <th>unique</th>
      <td>1</td>
      <td>1</td>
      <td>1</td>
    </tr>
    <tr>
      <th>top</th>
      <td>https://vietlott/vn/vi/choi/mega-6-45/thong-ke...</td>
      <td>M6B45</td>
      <td>18/07/2016</td>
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
    plt.grid()
    plt.show()

#Liet ke cac so  theo mật độ = số lần xuất hiện thay đổi
# lệch phải : 08 --> hầu như không có lần nào thay đổi sau 35 lần gần nhất thống kê.
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_27_45.png)
    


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
    plt.show

# Các tình huống trên biểu đồ và các legend được sử dụng để biểu thị giá trị trung bình và độ lệch chuẩn của dữ liệu trong cột tương ứng.
# Legend "Mean" (giá trị trung bình): Đường dọc đại diện cho giá trị trung bình của dữ liệu trong cột. 
# Nó giúp xác định giá trị trung bình của phân phối dữ liệu trên biểu đồ.
# Legend "Mean + Std" (giá trị trung bình + độ lệch chuẩn): Đường dọc đại diện cho giá trị trung bình cộng với độ lệch chuẩn của dữ liệu. 
# Nó cho thấy phạm vi mà khoảng 68% dữ liệu nằm trong đó (khi giả định dữ liệu tuân theo phân phối chuẩn).
# Legend "Mean - Std" (giá trị trung bình - độ lệch chuẩn): Đường dọc đại diện cho giá trị trung bình trừ đi độ lệch chuẩn của dữ liệu. 
# Nó cũng cho thấy phạm vi mà khoảng 68% dữ liệu nằm trong đó (khi giả định dữ liệu tuân theo phân phối chuẩn).
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_29_45.png)
    


<b>NHẬN XÉT:</b>
<div style="background-color: yellow;">
<span style="font-size: 12pt; color: red;"># Hàm Density và có cột mean, mean+std và mean-std như trên, với các số hạng vẽ biểu đồ mà đồ thị lệch</span></div>
<i>- Lệch sang hẳn cột meean+std làm tâm điểm thì số hạng trên biểu diễn có được coi là số hạng hiện tại biểu hiện thay đổi nhiều và tương lại cũng biến đổi nhiều nhất.</i>
<i>- Lệch sang mean-std làm tâm điểm thì là biểu hiện ngược lại ít thay đổi.</i>
<i>- Đúng, nếu đồ thị lệch sang mean + std làm tâm điểm, thì số hạng trên biểu đồ sẽ biểu thị sự biến đổi nhiều hơn và tương đối không ổn định hơn so với biểu đồ lệch sang mean - std làm tâm điểm.</i>
<i>- Khi lệch sang mean + std, các giá trị dữ liệu có xu hướng cao hơn giá trị trung bình và độ lệch chuẩn, điều này cho thấy sự biến đổi lớn trong dữ liệu. Điều này có thể cho thấy sự phân tán rộng hơn và sự không ổn định trong dữ liệu.</i>
<i>- Ngược lại, khi lệch sang mean - std, các giá trị dữ liệu có xu hướng thấp hơn giá trị trung bình và độ lệch chuẩn. Điều này cho thấy sự ổn định hơn và ít biến đổi hơn trongdữ liệu.</i>
<i>- 
Vì vậy, việc xem xét biểu đồ và các số hạng trên nó có thể giúp chúng ta nhận biết sự biến đổi và tính ổn định của dữ lệu.</i>>


```python
df = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
pd.set_option("display.max_columns",60)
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
      <th>S01</th>
      <th>S02</th>
      <th>S03</th>
      <th>S04</th>
      <th>S05</th>
      <th>S06</th>
      <th>S07</th>
      <th>S08</th>
      <th>S09</th>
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
      <th>ST</th>
      <th>Link</th>
      <th>Type</th>
      <th>BD</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>24/9/2023</td>
      <td>151</td>
      <td>137</td>
      <td>136</td>
      <td>160</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>143</td>
      <td>140</td>
      <td>158</td>
      <td>145</td>
      <td>138</td>
      <td>151</td>
      <td>132</td>
      <td>132</td>
      <td>146</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>150</td>
      <td>143</td>
      <td>162</td>
      <td>150</td>
      <td>141</td>
      <td>152</td>
      <td>148</td>
      <td>139</td>
      <td>161</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>135</td>
      <td>162</td>
      <td>132</td>
      <td>136</td>
      <td>144</td>
      <td>149</td>
      <td>132</td>
      <td>137</td>
      <td>168</td>
      <td>140</td>
      <td>146.400000</td>
      <td>https://vietlott/vn/vi/choi/mega-6-45/thong-ke...</td>
      <td>M6B45</td>
      <td>18/07/2016</td>
    </tr>
    <tr>
      <th>1</th>
      <td>27/9/2023</td>
      <td>151</td>
      <td>137</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>144</td>
      <td>140</td>
      <td>158</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>132</td>
      <td>132</td>
      <td>146</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>151</td>
      <td>144</td>
      <td>162</td>
      <td>150</td>
      <td>141</td>
      <td>153</td>
      <td>148</td>
      <td>139</td>
      <td>163</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>144</td>
      <td>149</td>
      <td>132</td>
      <td>137</td>
      <td>168</td>
      <td>140</td>
      <td>146.670000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2</th>
      <td>29/9/2023</td>
      <td>151</td>
      <td>138</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>132</td>
      <td>132</td>
      <td>146</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>151</td>
      <td>144</td>
      <td>163</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>148</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>144</td>
      <td>149</td>
      <td>132</td>
      <td>138</td>
      <td>168</td>
      <td>140</td>
      <td>146.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>157</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>147</td>
      <td>136</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>143</td>
      <td>151</td>
      <td>144</td>
      <td>163</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>148</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>137</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>144</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>140</td>
      <td>146.930000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>147</td>
      <td>137</td>
      <td>151</td>
      <td>167</td>
      <td>145</td>
      <td>144</td>
      <td>151</td>
      <td>144</td>
      <td>163</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>148</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>138</td>
      <td>149</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>145</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>141</td>
      <td>147.070000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>5</th>
      <td>6/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>161</td>
      <td>159</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>147</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>151</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>149</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>138</td>
      <td>150</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>137</td>
      <td>146</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>141</td>
      <td>147.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>6</th>
      <td>8/10/2023</td>
      <td>151</td>
      <td>139</td>
      <td>137</td>
      <td>162</td>
      <td>159</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>158</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>148</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>150</td>
      <td>139</td>
      <td>164</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>138</td>
      <td>146</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>168</td>
      <td>141</td>
      <td>147.330000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>7</th>
      <td>13/10/2023</td>
      <td>152</td>
      <td>139</td>
      <td>137</td>
      <td>162</td>
      <td>160</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>140</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>149</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>154</td>
      <td>150</td>
      <td>139</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>136</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>139</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>147.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>8</th>
      <td>15/10/2023</td>
      <td>152</td>
      <td>139</td>
      <td>137</td>
      <td>163</td>
      <td>161</td>
      <td>158</td>
      <td>158</td>
      <td>145</td>
      <td>141</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>149</td>
      <td>137</td>
      <td>152</td>
      <td>168</td>
      <td>145</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>164</td>
      <td>150</td>
      <td>141</td>
      <td>155</td>
      <td>150</td>
      <td>139</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>140</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>147.730000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>9</th>
      <td>18/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>163</td>
      <td>161</td>
      <td>158</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>149</td>
      <td>137</td>
      <td>153</td>
      <td>168</td>
      <td>146</td>
      <td>144</td>
      <td>152</td>
      <td>144</td>
      <td>165</td>
      <td>150</td>
      <td>141</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>156</td>
      <td>136</td>
      <td>163</td>
      <td>132</td>
      <td>140</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>147.870000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>10</th>
      <td>20/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>164</td>
      <td>161</td>
      <td>158</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>159</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>132</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>168</td>
      <td>146</td>
      <td>145</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>150</td>
      <td>142</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>156</td>
      <td>136</td>
      <td>164</td>
      <td>132</td>
      <td>140</td>
      <td>148</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.000000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>11</th>
      <td>22/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>164</td>
      <td>161</td>
      <td>158</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>160</td>
      <td>147</td>
      <td>139</td>
      <td>153</td>
      <td>133</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>145</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>150</td>
      <td>142</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>144</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>164</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>150</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.130000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>12</th>
      <td>25/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>165</td>
      <td>161</td>
      <td>159</td>
      <td>159</td>
      <td>145</td>
      <td>141</td>
      <td>160</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>133</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>145</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>164</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.270000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>13</th>
      <td>27/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>165</td>
      <td>161</td>
      <td>159</td>
      <td>160</td>
      <td>145</td>
      <td>141</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>134</td>
      <td>132</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>146</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>138</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>143</td>
      <td>148.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>14</th>
      <td>29/10/2023</td>
      <td>152</td>
      <td>140</td>
      <td>137</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>161</td>
      <td>145</td>
      <td>141</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>134</td>
      <td>133</td>
      <td>150</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>150</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.530000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>15</th>
      <td>1/11/2023</td>
      <td>153</td>
      <td>140</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>161</td>
      <td>145</td>
      <td>141</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>154</td>
      <td>134</td>
      <td>134</td>
      <td>151</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>132</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.670000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>16</th>
      <td>3/11/2023</td>
      <td>153</td>
      <td>141</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>162</td>
      <td>145</td>
      <td>142</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>155</td>
      <td>134</td>
      <td>134</td>
      <td>151</td>
      <td>137</td>
      <td>153</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>153</td>
      <td>145</td>
      <td>166</td>
      <td>151</td>
      <td>143</td>
      <td>155</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>17</th>
      <td>5/11/2023</td>
      <td>154</td>
      <td>141</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>162</td>
      <td>145</td>
      <td>142</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>156</td>
      <td>134</td>
      <td>134</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>146</td>
      <td>147</td>
      <td>153</td>
      <td>146</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>155</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>145</td>
      <td>139</td>
      <td>151</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>148.933333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>18</th>
      <td>8/11/2023</td>
      <td>154</td>
      <td>141</td>
      <td>138</td>
      <td>165</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>161</td>
      <td>147</td>
      <td>139</td>
      <td>156</td>
      <td>134</td>
      <td>134</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>156</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>169</td>
      <td>144</td>
      <td>149.070000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>19</th>
      <td>10/11/2023</td>
      <td>155</td>
      <td>141</td>
      <td>138</td>
      <td>166</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>162</td>
      <td>147</td>
      <td>139</td>
      <td>157</td>
      <td>135</td>
      <td>134</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>156</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>146</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>20</th>
      <td>12/11/2023</td>
      <td>155</td>
      <td>142</td>
      <td>138</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>139</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>152</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>165</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>165</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.330000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>21</th>
      <td>15/11/2023</td>
      <td>155</td>
      <td>143</td>
      <td>139</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>153</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>147</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>152</td>
      <td>143</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>136</td>
      <td>166</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>151</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.466667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>22</th>
      <td>17/11/2023</td>
      <td>155</td>
      <td>143</td>
      <td>139</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>154</td>
      <td>137</td>
      <td>154</td>
      <td>169</td>
      <td>148</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>153</td>
      <td>144</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>137</td>
      <td>157</td>
      <td>137</td>
      <td>166</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>152</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>23</th>
      <td>19/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>135</td>
      <td>154</td>
      <td>137</td>
      <td>154</td>
      <td>170</td>
      <td>149</td>
      <td>147</td>
      <td>153</td>
      <td>147</td>
      <td>166</td>
      <td>153</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>138</td>
      <td>157</td>
      <td>137</td>
      <td>166</td>
      <td>133</td>
      <td>140</td>
      <td>149</td>
      <td>152</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.733333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>24</th>
      <td>22/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>167</td>
      <td>162</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>136</td>
      <td>154</td>
      <td>137</td>
      <td>155</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>153</td>
      <td>148</td>
      <td>166</td>
      <td>153</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>138</td>
      <td>157</td>
      <td>137</td>
      <td>167</td>
      <td>133</td>
      <td>141</td>
      <td>149</td>
      <td>152</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>144</td>
      <td>149.866667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>25</th>
      <td>24/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>167</td>
      <td>163</td>
      <td>159</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>136</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>154</td>
      <td>148</td>
      <td>166</td>
      <td>153</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>137</td>
      <td>167</td>
      <td>133</td>
      <td>141</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.000000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>26</th>
      <td>26/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>163</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>142</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>137</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>154</td>
      <td>149</td>
      <td>166</td>
      <td>154</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>139</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>133</td>
      <td>141</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.133333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>27</th>
      <td>29/11/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>163</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>163</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>135</td>
      <td>137</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>147</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>157</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>140</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.266667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>28</th>
      <td>1/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>147</td>
      <td>140</td>
      <td>157</td>
      <td>136</td>
      <td>137</td>
      <td>154</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>148</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>140</td>
      <td>166</td>
      <td>147</td>
      <td>141</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>29</th>
      <td>3/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>147</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>137</td>
      <td>155</td>
      <td>137</td>
      <td>156</td>
      <td>170</td>
      <td>150</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>141</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>153</td>
      <td>132</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.533333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>30</th>
      <td>6/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>147</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>137</td>
      <td>155</td>
      <td>137</td>
      <td>157</td>
      <td>171</td>
      <td>151</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>154</td>
      <td>133</td>
      <td>139</td>
      <td>170</td>
      <td>145</td>
      <td>150.666667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>31</th>
      <td>8/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>143</td>
      <td>164</td>
      <td>148</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>138</td>
      <td>157</td>
      <td>171</td>
      <td>151</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>154</td>
      <td>134</td>
      <td>140</td>
      <td>170</td>
      <td>145</td>
      <td>150.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>32</th>
      <td>10/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>140</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>163</td>
      <td>145</td>
      <td>144</td>
      <td>165</td>
      <td>149</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>157</td>
      <td>171</td>
      <td>151</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>151</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>171</td>
      <td>145</td>
      <td>150.933333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>33</th>
      <td>13/12/2023</td>
      <td>156</td>
      <td>143</td>
      <td>141</td>
      <td>168</td>
      <td>164</td>
      <td>160</td>
      <td>164</td>
      <td>145</td>
      <td>144</td>
      <td>165</td>
      <td>150</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>157</td>
      <td>171</td>
      <td>152</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>149</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.066667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>34</th>
      <td>15/12/2023</td>
      <td>157</td>
      <td>143</td>
      <td>141</td>
      <td>168</td>
      <td>165</td>
      <td>160</td>
      <td>164</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>157</td>
      <td>171</td>
      <td>153</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>147</td>
      <td>142</td>
      <td>152</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>35</th>
      <td>17/12/2023</td>
      <td>157</td>
      <td>143</td>
      <td>142</td>
      <td>168</td>
      <td>165</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>138</td>
      <td>156</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>149</td>
      <td>155</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>142</td>
      <td>153</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.333333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>36</th>
      <td>20/12/2023</td>
      <td>157</td>
      <td>143</td>
      <td>142</td>
      <td>168</td>
      <td>166</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>141</td>
      <td>157</td>
      <td>137</td>
      <td>139</td>
      <td>157</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>139</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>134</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.466667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>37</th>
      <td>22/12/2023</td>
      <td>157</td>
      <td>144</td>
      <td>142</td>
      <td>168</td>
      <td>166</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>158</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>149</td>
      <td>167</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>140</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>135</td>
      <td>142</td>
      <td>150</td>
      <td>155</td>
      <td>134</td>
      <td>140</td>
      <td>172</td>
      <td>145</td>
      <td>151.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>38</th>
      <td>24/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>145</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>158</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>149</td>
      <td>168</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>140</td>
      <td>157</td>
      <td>138</td>
      <td>167</td>
      <td>135</td>
      <td>142</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>172</td>
      <td>145</td>
      <td>151.733333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>39</th>
      <td>27/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>159</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>154</td>
      <td>150</td>
      <td>156</td>
      <td>150</td>
      <td>168</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>141</td>
      <td>157</td>
      <td>139</td>
      <td>167</td>
      <td>135</td>
      <td>143</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>172</td>
      <td>145</td>
      <td>151.866667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>40</th>
      <td>29/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>157</td>
      <td>138</td>
      <td>139</td>
      <td>160</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>155</td>
      <td>150</td>
      <td>157</td>
      <td>150</td>
      <td>168</td>
      <td>154</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>141</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>172</td>
      <td>145</td>
      <td>152.000000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>41</th>
      <td>31/12/2023</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>144</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>139</td>
      <td>160</td>
      <td>139</td>
      <td>158</td>
      <td>171</td>
      <td>155</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>142</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>151</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>173</td>
      <td>145</td>
      <td>152.133333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>42</th>
      <td>3/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>145</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>139</td>
      <td>160</td>
      <td>139</td>
      <td>158</td>
      <td>172</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>143</td>
      <td>166</td>
      <td>148</td>
      <td>143</td>
      <td>153</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>134</td>
      <td>141</td>
      <td>173</td>
      <td>145</td>
      <td>152.266667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>43</th>
      <td>5/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>142</td>
      <td>168</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>139</td>
      <td>161</td>
      <td>139</td>
      <td>158</td>
      <td>172</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>139</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>141</td>
      <td>173</td>
      <td>145</td>
      <td>152.400000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>44</th>
      <td>7/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>166</td>
      <td>151</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>159</td>
      <td>172</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>144</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>141</td>
      <td>173</td>
      <td>146</td>
      <td>152.533333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>45</th>
      <td>10/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>173</td>
      <td>156</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>158</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>144</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>142</td>
      <td>173</td>
      <td>146</td>
      <td>152.666667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>46</th>
      <td>12/1/2024</td>
      <td>158</td>
      <td>145</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>146</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>173</td>
      <td>157</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>168</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>135</td>
      <td>143</td>
      <td>173</td>
      <td>146</td>
      <td>152.800000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>47</th>
      <td>14/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>147</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>140</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>174</td>
      <td>158</td>
      <td>150</td>
      <td>157</td>
      <td>151</td>
      <td>169</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>140</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>143</td>
      <td>173</td>
      <td>146</td>
      <td>152.933333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>48</th>
      <td>17/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>147</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>140</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>158</td>
      <td>151</td>
      <td>157</td>
      <td>151</td>
      <td>169</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>141</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>144</td>
      <td>174</td>
      <td>146</td>
      <td>153.066667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>49</th>
      <td>19/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>148</td>
      <td>146</td>
      <td>168</td>
      <td>152</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>159</td>
      <td>151</td>
      <td>157</td>
      <td>151</td>
      <td>170</td>
      <td>155</td>
      <td>145</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>149</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>141</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>146</td>
      <td>153.200000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>50</th>
      <td>21/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>165</td>
      <td>148</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>160</td>
      <td>151</td>
      <td>158</td>
      <td>152</td>
      <td>170</td>
      <td>155</td>
      <td>146</td>
      <td>159</td>
      <td>152</td>
      <td>145</td>
      <td>166</td>
      <td>150</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>141</td>
      <td>168</td>
      <td>135</td>
      <td>145</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>146</td>
      <td>153.333333</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>51</th>
      <td>24/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>148</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>175</td>
      <td>160</td>
      <td>151</td>
      <td>158</td>
      <td>152</td>
      <td>170</td>
      <td>155</td>
      <td>146</td>
      <td>160</td>
      <td>152</td>
      <td>145</td>
      <td>167</td>
      <td>150</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>158</td>
      <td>142</td>
      <td>168</td>
      <td>135</td>
      <td>146</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>147</td>
      <td>153.466667</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>52</th>
      <td>26/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>143</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>152</td>
      <td>170</td>
      <td>155</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>145</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>159</td>
      <td>142</td>
      <td>168</td>
      <td>135</td>
      <td>146</td>
      <td>152</td>
      <td>155</td>
      <td>136</td>
      <td>145</td>
      <td>175</td>
      <td>147</td>
      <td>153.600000</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>53</th>
      <td>28/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>146</td>
      <td>168</td>
      <td>153</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>141</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>146</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>159</td>
      <td>143</td>
      <td>168</td>
      <td>135</td>
      <td>146</td>
      <td>152</td>
      <td>156</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>153.755556</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>54</th>
      <td>31/1/2024</td>
      <td>158</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>147</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>142</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>146</td>
      <td>167</td>
      <td>151</td>
      <td>143</td>
      <td>154</td>
      <td>142</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>146</td>
      <td>152</td>
      <td>157</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>153.888889</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>55</th>
      <td>2/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>147</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>143</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>151</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>147</td>
      <td>167</td>
      <td>152</td>
      <td>144</td>
      <td>154</td>
      <td>143</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>146</td>
      <td>152</td>
      <td>157</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.022222</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>56</th>
      <td>4/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>148</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>161</td>
      <td>139</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>152</td>
      <td>159</td>
      <td>153</td>
      <td>170</td>
      <td>156</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>152</td>
      <td>144</td>
      <td>155</td>
      <td>143</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>147</td>
      <td>152</td>
      <td>157</td>
      <td>136</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.155556</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>57</th>
      <td>7/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>166</td>
      <td>149</td>
      <td>148</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>161</td>
      <td>140</td>
      <td>160</td>
      <td>176</td>
      <td>160</td>
      <td>153</td>
      <td>159</td>
      <td>153</td>
      <td>171</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>152</td>
      <td>144</td>
      <td>155</td>
      <td>143</td>
      <td>160</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>152</td>
      <td>157</td>
      <td>137</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.288889</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>58</th>
      <td>11/2/2024</td>
      <td>159</td>
      <td>146</td>
      <td>144</td>
      <td>169</td>
      <td>167</td>
      <td>160</td>
      <td>167</td>
      <td>149</td>
      <td>148</td>
      <td>168</td>
      <td>154</td>
      <td>143</td>
      <td>158</td>
      <td>141</td>
      <td>144</td>
      <td>161</td>
      <td>140</td>
      <td>161</td>
      <td>176</td>
      <td>160</td>
      <td>153</td>
      <td>159</td>
      <td>153</td>
      <td>171</td>
      <td>157</td>
      <td>146</td>
      <td>161</td>
      <td>152</td>
      <td>148</td>
      <td>167</td>
      <td>153</td>
      <td>144</td>
      <td>156</td>
      <td>143</td>
      <td>161</td>
      <td>143</td>
      <td>168</td>
      <td>136</td>
      <td>148</td>
      <td>152</td>
      <td>158</td>
      <td>137</td>
      <td>146</td>
      <td>175</td>
      <td>147</td>
      <td>154.422222</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
</div>



<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.3. Hàm sns.boxplot mở rộng so sánh với Giá trị thực để xác định độ thay đổi / tổng từng giá trị của dữ liệu số</b>
<b>Chú thích:</b>
<i>- Hàm sns.boxplot trong thư viện Seaborn được sử dụng để vẽ biểu đồ hộp (box plot). 
Biểu đồ hộp cho phép chúng ta hiển thị phân phối của một biến dữ liệu và các thông số thống kê liên quan.</i>
<i>- Thông qua biểu đồ hộp, chúng ta có thể trực quan hóa các thông số như giá trị trung vị (median), phạm vi (range), tứ phân vị (quartiles), 
và các giá trị ngoại lệ (outliers). Điều này giúp chúng ta có cái nhìn tổng quan về sự phân bố và biến động của dữ liệu.</i>
<i>- Tuy nhiên, trong phân tích giá trị về diễn biến tổng khối lượng so với giá trị diễn biến thay đổi như nến (volume trong chứng khoán), 
biểu đồ hộp có thể không phù hợp.</i> 
<i>- Thông thường, biểu đồ hộp được sử dụng để phân tích các biến dữ liệu số (numerical variables) và không có sự phụ thuộc giữa các mẫu dữ liệu.</i>
<i>- Trong trường hợp giá trị diễn biến tổng khối lượng và giá trị diễn biến thay đổi như nến trong chứng khoán, có thể sử dụng các biểu đồ khác
như biểu đồ đường (line plot) hoặc biểu đồ thanh (bar plot) để biểu diễn sự biến đổi của dữ liệu theo thời gian hoặc các nhóm khác nhau.</i>


```python
for i in df.select_dtypes(include="number").columns:
    plt.figure(figsize=(15,6))
    sns.boxplot(data=df,x=i)
    plt.grid()
    plt.show()

# poe AI: tôi nhìn thấy có biểu đồ dạng Box nhưng lại có:
# 1.  02 ký hiệu o tròn không liền hoặc không nằm trên đường line, hoặc 
# 2.  dạng chỉ có 1 , 2, 3 chữ o tròn, hoặc 
# 3.  có 1 o tròn nằm bên trái bên phải lại là box có line hoặc 
# 4.  có 2 o nằm bên phải còn bên trái lại có 1 box có line, 
# 5.  dạng có 2 line và ở giữa có 1 box, 
# 6.  dạng có 2 line ở 2 bên và 1 box bị chia đôi, 
# 7.  dạng có 2 o tròn bên trái chia đôi bằng 1 line dọc và 4 o tròn bên phải, 
# 8.  dạng bên trái có line và 1 box rất to bên phải hoặc ngược lại, 
# 9.  dạng có 1 box duy nhất to và có 1 đường line dọc chia đôi ở giữa, 
# 10. dạng có 1 box duy nhất to và có 1 đường line dọc chia đôi lệch bên trái, 
# 11. dạng có 1 box duy nhất to và có 1 đường line dọc chia đôi lệch bên phải, thì những biểu đồ trên thể hiện số liệu gì?
    
#Dựa vào mô tả chi tiết về các biểu đồ box plot trong câu hỏi của bạn, dưới đây là một giải thích về từng trường hợp:
#1. Hai ký hiệu o tròn không liền hoặc không nằm trên đường line: Đây là trường hợp khi có hai outliers không liên tục trong dữ liệu.
#2. Số lượng o tròn khác nhau (1, 2, 3): Số lượng o tròn biểu thị số lượng outliers tương ứng trong dữ liệu. 
#         Ví dụ: 1 o tròn có thể chỉ ra một outlier duy nhất, trong khi 2 o tròn có thể chỉ ra hai outliers.
#3. Box với line ở một bên và o tròn ở phía bên kia: Đây là trường hợp khi có một phân phối dữ liệu không đồng nhất. 
#        Box với line thể hiện phần trung bình của dữ liệu, trong khi o tròn biểu thị sự không đồng nhất hoặc các giá trị bất thường nằm ở phía bên kia.
#4. Dạng có 2 line và ở giữa có 1 box: Đây là trường hợp khi dữ liệu được chia thành hai phân nhóm và 
#        box ở giữa biểu thị phần trung bình của mỗi phân nhóm.
#5. Dạng có 2 line ở 2 bên và 1 box bị chia đôi: Đây là trường hợp khi dữ liệu được chia thành hai phân nhóm và 
#        box bị chia đôi biểu thị phần trung bình của mỗi phân nhóm.
#6. Dạng có 2 o tròn bên trái chia đôi bằng 1 line dọc và 4 o tròn bên phải: Đây là trường hợp khi dữ liệu được chia thành hai phân nhóm, và 
#        mỗi phân nhóm có các outliers riêng biệt.
#7. Dạng bên trái có line và 1 box rất to bên phải hoặc ngược lại: Đây là trường hợp khi dữ liệu không đồng nhất và 
#        có một phân nhóm có độ phân tán lớn hơn phân nhóm còn lại.
#8. Dạng có 1 box duy nhất to và có 1 đường line dọc chia đôi ở giữa: Đây là trường hợp khi dữ liệu có một phân nhóm duy nhất và 
#        đường line dọc chia đôi biểu thị phần trung bình của phân nhóm này.
#9. Dạng có 1 box duy nhất to và có 1 đường line dọc chia đôi lệch bên trái hoặc bên phải: Đây là trường hợp khi dữ liệu có một phân nhóm duy nhất và 
#         đường line dọc chia đôi lệch biểu thị phần trung bình của phân nhóm này.
#Tuy nhiên, để hiểu rõ hơn về các biểu đồ và ý nghĩa của chúng, nên xem xét kết hợp với các thông số thống kê khác và 
#    kiến thức về lĩnh vực dữ liệu của bạn.

#-->Result Analysis  Insight ()
# TB: (1,2),3), 4), (5),(6),(7, (9, (10, (12), 13), (14, (15, 16), (18, (19), (20, (21, 22) 23), (25),(26), 27), (31, 34), (35), 36), 37), (38, (41, 45)
# 2:O:  8)  
# 1TB + 1P:0 : (32, (44
# 2T:0 + | + 4P:0: (11
# 1T:0 + | + 2P:0: (17
# 1T:0 + 1TB + 1P:0: 
# 1T:0 + 1TB : 28), 24), 33)
# 2T:0 + 1TB : 30) 
# 1TB + 2P:0 : 
# 1TB + 1 TB + 2P:0: (29
# 3T:0 + 1TB : 39), 40)
# | + 2P:0 : (42
# 2T:0 + | + 1P:0 : 43)
# --> TB -->  
#S1: 01 .. 5, 
#S2: 6 .. 12, 
#S3: 13 .. 19, 
#S4: 20 .. 25, 
#S5: 26 .. 35, 
#-------------
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_44.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_33_45.png)
    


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
for i in ['S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08', 'S09',
       'S10', 'S11', 'S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19',
       'S20', 'S21', 'S22', 'S23', 'S24', 'S25', 'S26', 'S27', 'S28', 'S29',
       'S30', 'S31', 'S32', 'S33', 'S34', 'S35', 'S36', 'S37', 'S38', 'S39',
       'S40', 'S41', 'S42', 'S43', 'S44', 'S45']:
    plt.figure(figsize=(15,6))
    sns.scatterplot(data=df,y='Date',x=i)
    plt.grid()
    plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_0.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_1.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_2.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_3.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_4.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_5.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_6.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_7.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_8.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_9.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_10.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_11.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_12.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_13.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_14.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_15.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_16.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_17.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_18.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_19.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_20.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_21.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_22.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_23.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_24.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_25.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_26.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_27.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_28.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_29.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_30.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_31.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_32.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_33.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_34.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_35.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_36.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_37.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_38.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_39.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_40.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_41.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_42.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_43.png)
    



    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_35_44.png)
    



```python

```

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
import networkx as nx
import matplotlib.pyplot as plt
# Tạo đồ thị
G = nx.Graph()
# Thêm các nút vào đồ thị
sequences = [
# Lap bang Chart Vietlott.vn > Chart Cluster Stack  M6B45 (21.1.2024)
[60,61,62,63,64,65,66,67,68,69], #x0
[8,15,20,24,43,44], #1
[14,19,21,36], #2
[2,42], #3
[10,11,27,39], #4 --> 1 node (40) older
[12,18,29,],  #5
[3,4,45],  #6
[9,16,31,33], #7
[40 ], #8	--> bỏ 8?, 29?
[23,25,34], #9 --> 1 node (21, 32) older
[22,35,37], #10
[ ], #11
[1,5,24,42], #12 --> 1 node (36)  vs 1 node (25,23)   vs --> 1 node (26,37,45,6,4,39,24,27) bỏ 13?,26, 37, 14?, 4,6, 12?, 15?,11?,10?
[13,38], #13	 --> 1 node (26,37,45,6,4,39,24,27) bỏ 13?,
[32],  #14 --> 1 node (26,37,45,6,4,39,24,27)  bỏ 14?,
[7],   #15--> 1 node (26,37,45,6,4,39,24,27)	bỏ 15? 26?
[],  #16
[28 ],  #17	--> 1 node (30)
[17,41],  #18
[],  #19--> 1 node (13) --> bỏ 19?
[ ], #20
[],  #21
[],  #22
[],  #23
[],  #24
[6],  #25
[],  #26
[26],  #27 --> 1 node (35)
[],  #28
[30],  #29
[],  #30
[],  #31
[], #32
[], #33
[], #34
[], #35   --> 1 node (8)
 ]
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
plt.figure(figsize=(12, 8))
nx.draw_networkx(G, pos, labels=labels, node_size=200, font_size=10, font_color='red', node_color='none', edge_color='gray', linewidths=1)
plt.axis('off')
plt.tight_layout()  # Tự động điều chỉnh khoảng cách giữa các nút
plt.show()

```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_38_0.png)
    



```python
# quay ngau nhien lay ra 3 so (6.12.2023 15:00 pm)
"25 3 32 29 10 22"
"21 34 29 18 5 6"
"30 10 33 17 19 34"
```


```python
import random
#0
#print(random.randrange(7,44))

class Node:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None
        self.center = None

def postorder_traversal(node):
    if node is None:
        return

    # Duyệt cây con bên trái của nút
    postorder_traversal(node.left)

    # Duyệt cây con bên phải của nút
    postorder_traversal(node.right)

    # Duyệt cây con bên phải của nút
    postorder_traversal(node.center)

    # In giá trị của nút
    print(node.value, end=" ")

# Tạo cây theo thứ tự đã mô tả
root = Node("11 15 16 17 42 43,")
root.left = Node("18 19 20 29 41,")
root.right = Node("12 14 21 32,")
root.left.left = Node("5 10 27,")
root.left.right = Node("9 22 24 38 39,")
root.left.center = Node("4 6 23 25 36,")
root.right.center = Node("34 45,")
root.right.left = Node("1 37,")
root.right.right = Node("3 26 2 7 8 13 28 30 31 33 35 40 44, ")

# Thực hiện truyền tải theo thứ tự sau
postorder_traversal(root)


#- Lap bang Chart Vietlott.vn > Chart Cluster Stack  M6B45
#	+ chọn Liên tiếp tăng 1 kỳ gần nhất: 12, 14, 16, 21, 29, 32, 
#	+	chọn liên tiếp tăng 2 kỳ gần nhất:  5, 10, 27,  
#	+ 		chọn liên tiếp tăng sau 3 kỳ gần nhất: 9, 22, 24, 38, 39,  
#	+ 			chọn liên tiếp tăng sau 4 kỳ gần nhất: 4, 6, 15, 23, 25, 36, 
#	+				chọn liên tiếp tăng sau 5 kỳ gần nhất: 	 18, 34, 41, 45
#	+					chọn liên tiếp tăng sau 6 kỳ gần nhất: 	20, 37
#	+						chọn liên tiếp tăng sau 7 kỳ gần nhất: 1, 19, 26 	 
#	+						chọn liên tiếp tăng sau 8 kỳ gần nhất: , 
#	+							chọn liên tiếp tăng sau 9 kỳ gần nhất: 2, 30,
#	+								chọn liên tiếp tăng sau 10 kỳ gần nhất: 7, 	8, 11, 13, 17, 28, 31, 33, 35, 40, 42, 43, 44
# Lay chọn số theo Tử vi ngày / tuổi hợp số may mắn: ví dụ: 1,3,9  +  0,8,10
import random
#0
print(random.randrange(12,32))
#1
print(random.randrange(2,32))
#2
#print(random.randrange(9,42))
#3
print(random.randrange(1,36))
#4
#print(random.randrange(2,45))
#5
#print(random.randrange(15,39))
#6
#print(random.randrange(1,34))
#7
#print(random.randrange(16,41))
#8
print(random.randrange(2,37))
#9
print(random.randrange(2,31))
#10
print(random.randrange(1,44))

#https://matplotlib.org/stable/plot_types/basic/stem.html#sphx-glr-plot-types-basic-stem-py
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('_mpl-gallery')

# make data
x = 0.5 + np.arange(8)
y = [4.8, 5.5, 3.5, 4.6, 6.5, 6.6, 2.6, 3.0]

# plot
fig, ax = plt.subplots()

ax.stem(x, y)

ax.set(xlim=(0, 8), xticks=np.arange(1, 8),
       ylim=(0, 8), yticks=np.arange(1, 8))

plt.show()
```


```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
```


```python
well_data1 = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
well_data1 = well_data1[['S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08', 'S09', 'S10', 'S11', 'S12']]
figure = plt.figure(figsize=(15,5))
sns.heatmap(well_data1)
plt.show()
corr = well_data1.corr()
corr
sns.heatmap(corr, cmap='RdBu', vmin=0, vmax=1, annot=True, annot_kws={'fontsize':8})
```


```python
well_data2 = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
well_data2 = well_data2[['S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19']]
figure = plt.figure(figsize=(15,5))
sns.heatmap(well_data2)
plt.show()
corr = well_data2.corr()
corr
sns.heatmap(corr, cmap='RdBu', vmin=0, vmax=1, annot=True, annot_kws={'fontsize':8})
```


```python
well_data3 = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
well_data3 = well_data3[['S19','S20', 'S21', 'S22', 'S23', 'S24', 'S25', 'S26']]
figure = plt.figure(figsize=(15,5))
sns.heatmap(well_data3)
plt.show()
corr = well_data3.corr()
corr
sns.heatmap(corr, cmap='RdBu', vmin=0, vmax=1, annot=True, annot_kws={'fontsize':8})
```


```python
well_data4 = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
well_data4 = well_data4[['S26','S27','S28','S29','S30', 'S31', 'S32', 'S33', 'S34']]
figure = plt.figure(figsize=(15,5))
sns.heatmap(well_data4)
plt.show()
corr = well_data4.corr()
corr
sns.heatmap(corr, cmap='RdBu', vmin=0, vmax=1, annot=True, annot_kws={'fontsize':8})
```


```python
well_data5 = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
well_data5 = well_data5[['S34', 'S35', 'S36']]
figure = plt.figure(figsize=(15,5))
sns.heatmap(well_data5)
plt.show()
corr = well_data5.corr()
corr
sns.heatmap(corr, cmap='RdBu', vmin=0, vmax=1, annot=True, annot_kws={'fontsize':8})
```


```python
well_data6 = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
well_data6 = well_data6[['S36','S37','S38','S39','S40','S41','S42','S43','S44','S45']]
figure = plt.figure(figsize=(15,5))
sns.heatmap(well_data6)
plt.show()
corr = well_data6.corr()
corr
sns.heatmap(corr, cmap='RdBu', vmin=0, vmax=1, annot=True, annot_kws={'fontsize':8})
```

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
import networkx as nx
import matplotlib.pyplot as plt
# Tạo đồ thị
G = nx.Graph()
# Thêm các nút vào đồ thị
sequences = [
[61,62,63,64,65,66], #x0
[19], #1--> bỏ 40, 29,14,9
[13,44], #2--> bỏ 34,23,25
[16,35,37], #3 --> bỏ 39,22
[], #4 --> bỏ 36,8
[1,5,24],  #5 --> bỏ 43,2
[],  #6--> bỏ 38,12
[], #7--> bỏ 32,21,15
[7,18], #8	--> bỏ 33, 31,3
[10], #9 -->bỏ 11,
[],   #10--> bỏ 28
[41], #11,17
[],  #12 --> bỏ 42
[],    #13	 
[],    #14 
[], #15--> bỏ 27
[],    #16
[], #17--> bỏ 4,6
[],  #18--> bỏ 45
[],    #19
[], #20--> bỏ 26
[],    #21
[],  #22--> bỏ 30
[],    #23
[],    #24
[],    #25
[],    #26
[],    #27 
[],    #28
[],    #29
[],    #30
[],    #31
[],    #32
[],    #33
[],    #34
[],    #35   
 ]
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
plt.figure(figsize=(12, 8))
nx.draw_networkx(G, pos, labels=labels, node_size=200, font_size=10, font_color='red', node_color='none', edge_color='gray', linewidths=1)
plt.axis('off')
plt.tight_layout()  # Tự động điều chỉnh khoảng cách giữa các nút
plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_49_0.png)
    



```python
#Tập hợp của cả A và B xử lý Sortlist, Postpose, deduplicate numbers:
#A: [13,16,19,35,44] vs [7,10,18]
#B: [20,13,19,16,23,22,44,25] vs [18,10,7,21]
#--> 7	10	13	16	18	19	20	21	22	23	25	35	44
#viết hàm python ngẫu nhiên liên tiếp để chọn ra 6 số ngẫu nhiên không trùng duy nhất và tăng dần trong dãy số trên ?
#Để chọn ra 6 số ngẫu nhiên không trùng lặp và tăng dần từ dãy số đã cho, bạn có thể thực hiện các bước sau:
#1. Sắp xếp dãy số theo thứ tự tăng dần.
#2. Chọn 6 số ngẫu nhiên từ dãy số đã sắp xếp.
#Dưới đây là một hàm Python để thực hiện công việc này:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers

sequence = [7,10,13,16,18,19,20,21,22,23,25,35,44]
k = 6
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)
# --> Bấm 5 lần chọn: [35, 7, 13, 23, 25, 10]
```

    [35, 7, 13, 23, 25, 10]
    


```python
#20.12.2023 --> [15, 1, 13, 16, 6, 3],  [13, 34, 20, 1, 3, 4], [16, 34, 26, 10, 6, 12]
#24.12.2023 -->  [7, 28, 2, 34, 3, 40]  [44, 18, 2, 16, 38, 1] [3, 44, 41, 9, 5, 18]
#5.1.2024 --> [35, 7, 13, 23, 25, 10]
```


```python
import pandas as pd
from itertools import combinations

# Đọc dữ liệu từ file CSV
data = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")

# Xóa cột 'Date' và chuyển đổi thành ma trận numpy
X = data.iloc[:, 1:].values

# Tính tổng số lần xuất hiện của mỗi số từ 1 đến 45
sum_counts = X.sum(axis=0)

# Tìm ra 6 số có khả năng cao nhất không trùng nhau
top_6_nums = []

for _ in range(6):
    max_index = sum_counts.argmax()
    top_6_nums.append(max_index + 1)
    sum_counts[max_index] = 0

# In ra 6 số có khả năng cao nhất không trùng nhau
print("6 số có khả năng cao nhất không trùng nhau:", top_6_nums)
```

    6 số có khả năng cao nhất không trùng nhau: [44, 19, 24, 4, 37, 30]
    

<h2><b>4. Các Hàm thủ tục Thống kê và Phân tích Dữ liệu --> Analytics/Statistic Data</b></h2>
<b>4.8. Hàm Đồ Thị nhiệt - Heatmap() làm việc với biểu đồ heatmap (đồ thị nhiệt) và tính toán ma trận tương quan của dữ liệu đầu vào.</b>
<b>Mục đích chính của đoạn mã này là:</b>
<i>- Đọc dữ liệu từ tệp CSV: Dữ liệu được đọc từ tệp CSV với đường dẫn đã cho sử dụng hàm pd.read_csv() và lưu vào biến well_data6.
Thiết lập tùy chọn hiển thị: Sử dụng hàm pd.set_option() để thiết lập tùy chọn hiển thị, trong trường hợp này là display.max_rows. 
Giá trị của display.max_rows được thiết lập là số hàng trong df cộng 1.</i>
<i>- Lựa chọn các cột dữ liệu: Dữ liệu trong well_data6 được lựa chọn chỉ bao gồm các cột 'S1' đến 'S45'
bằng cách truy cập vào well_data6 và chỉ định danh sách tên các cột.</i>
<i>- Tạo biểu đồ heatmap: Một đối tượng hình ảnh (figure) được tạo ra với kích thước 15x5 sử dụng plt.figure(figsize=(15,5)). 
Biểu đồ heatmap được tạo ra sử dụng hàm sns.heatmap() và dữ liệu từ well_data6. 
Điều này tạo ra một biểu đồ nhiệt với các giá trị dữ liệu được màu sắc hóa và hiển thị trên màn hình.</i>
<i>- Tính toán ma trận tương quan: Sử dụng well_data6.corr(), ma trận tương quan của dữ liệu trong well_data6 được tính toán và lưu vào biến corr.</i>
<i>- Vẽ biểu đồ heatmap của ma trận tương quan: Sử dụng hàm sns.heatmap() một lần nữa, biểu đồ heatmap của ma trận tương quan được vẽ.</i>
<i>- Trong trường hợp này, biểu đồ heatmap được màu sắc bằng cmap 'RdBu' (Red-Blue colormap), giá trị tối thiểu và tối đa của màu sắc được đặt là 1, 
các giá trị tương quan được chú thích trên biểu đồ và cỡ chữ của chú thích được đặt là 8.</i>
<i>- Tóm lại, đoạn mã trên được sử dụng để tạo biểu đồ heatmap của dữ liệu từ tệp CSV và tính toán ma trận tương quan của dữ liệu đó. 
Mục đích của nó là trực quan hóa dữ liệu và hiển thị mối quan hệ tương quan giữa các cột dữ liệu trong biểu đồ heatmap.</i>


```python
#[44, 19, 24, 4, 37, 30]
well_data6 = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
pd.set_option("display.max_rows",df.shape[0]+1)
well_data6 = well_data6[['S01','S02','S03','S04','S05','S06','S07','S08','S09','S10','S11','S12','S13','S14','S15','S16','S17','S18','S19','S20','S21','S22','S23','S24','S25','S26','S27','S28','S29','S30','S31','S32','S33','S34','S35','S36','S37','S38','S39','S40','S41','S42','S43','S44','S45']]
figure = plt.figure(figsize=(15,5))
sns.heatmap(well_data6)
#plt.show()
corr = well_data6.corr()
corr
sns.heatmap(corr, cmap='RdBu', vmin=1, vmax=1, annot=True, annot_kws={'fontsize':8})
```




    <Axes: >




    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_54_1.png)
    



```python
import networkx as nx
import matplotlib.pyplot as plt
# Tạo đồ thị
G = nx.Graph()
# Thêm các nút vào đồ thị
sequences = [
# Lap bang Chart Vietlott.vn > Chart Cluster Stack  M6B45 (5.1.2024)
[61,62,63,64,65,66], #x0
[19,20], #1 --> bỏ 9,14, 29,40
[13,23,25,44], #2 --> bỏ 34
[16,22,35,37], #3--> bỏ 39
[], #4 --> bỏ 8,36
[1,5,24],  #5--> bỏ 2,43
[],  #6 --> bỏ 12,38
[21], #7 --> bỏ 15,32
[7,18], #8	--> bỏ 3,31,33
[10], #9 --> bỏ 11
[], #10 --> bỏ 28
[41], #11 --> bỏ 17
[], #12 --> bỏ 42
[], #13	 --> 1 node (26,37,45,6,4,39,24,27) bỏ 13?,
[],  #14 --> 1 node (26,37,45,6,4,39,24,27)  bỏ 14?,
[27],   #15--> 1 node (26,37,45,6,4,39,24,27)	bỏ 15? 26?
[],  #16
[4,6],  #17	--> 1 node (30)
[],  #18 --> bỏ 45
[],  #19--> 1 node (13) --> bỏ 19?
[], #20 --> bỏ 26
[],  #21
[30],  #22
[],  #23
[],  #24
[],  #25
[],  #26
[],  #27 --> 1 node (35)
[],  #28
[],  #29
[],  #30
[],  #31
[], #32
[], #33
[], #34
[], #35   --> 1 node (8)
 ]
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
plt.figure(figsize=(12, 8))
nx.draw_networkx(G, pos, labels=labels, node_size=200, font_size=10, font_color='red', node_color='none', edge_color='gray', linewidths=1)
plt.axis('off')
plt.tight_layout()  # Tự động điều chỉnh khoảng cách giữa các nút
plt.show()
```


```python
#Tập hợp của cả A và B xử lý Sortlist, Postpose, deduplicate numbers:
#A: [13,16,19,35,44] vs [7,10,18]
#B: [20,13,19,16,23,22,44,25] vs [18,10,7,21]
#--> 7	10	13	16	18	19	20	21	22	23	25	35	44
#D: [10,16,22,44,19,32,20]
#E: [44, 19, 24, 4, 37, 30]
#--> [4,7,10,13,16,18,19,20,21,22,23,24,25,30,32,35,37,44]
#viết hàm python ngẫu nhiên liên tiếp để chọn ra 6 số ngẫu nhiên không trùng duy nhất và tăng dần trong dãy số trên ?
#Để chọn ra 6 số ngẫu nhiên không trùng lặp và tăng dần từ dãy số đã cho, bạn có thể thực hiện các bước sau:
#1. Sắp xếp dãy số theo thứ tự tăng dần.
#2. Chọn 6 số ngẫu nhiên từ dãy số đã sắp xếp.
#Dưới đây là một hàm Python để thực hiện công việc này:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers

sequence = [4,7,10,13,16,18,19,20,21,22,23,24,25,30,32,35,37,44]
k = 6
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)
# -->5.1.2024: Bấm 5 lần chọn: [35, 7, 13, 23, 25, 10]
# -->5.1.2024: Bấm 7 lần chọn A,B,D,E: [7, 25, 10, 23, 24, 13]
```

    [20, 16, 44, 37, 22, 21]
    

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
x = np.random.choice([2, 3, 5, 7, 11, 13, 17, 19, 23, 27, 31, 37, 41, 43], size=45)
y = np.random.choice([2, 3, 5, 7, 11, 13, 17, 19, 23, 27, 31, 37, 41, 43], size=45)
scale = np.random.choice([2, 3, 5, 7, 11, 13, 17, 19, 23, 27, 31, 37, 41, 43], size=45)

fig, ax = plt.subplots()

# Map each onto a scatterplot we'll create with Matplotlib
ax.scatter(x=x, y=y, c=scale, s=np.abs(scale)*10)
ax.set(title="Some random data, created with JupyterLab!")
plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_58_0.png)
    


**CHỮ IN HOA VÀ ĐÂM**
# MARKDOWN TRONG JUPYTER NOTEBOOK
> <div style="background-color: yellow;">
    <span style="font-size: 14pt; color: red;">Đây là một đoạn văn bản viết hoa, đậm, kích thước font > 14pt, màu chữ đỏ, nền vàng.</span>
</div>

> Youtube: <iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID" frameborder="0" allowfullscreen></iframe>
<div>
    <iframe src="https://example.com/iframe_url1" width="560" height="315" frameborder="0" allowfullscreen></iframe>
</div>
<div>
    <iframe src="https://example.com/iframe_url2" width="560" height="315" frameborder="0" allowfullscreen></iframe>
</>
```

Bạn có thể thay thế `https://example.com/iframe_url1` và `https://example.com/iframe_url2` bằng các URL iframe thực tế bạn muốn nhúng.`

Trong đó, `VIDEO_ID` là ID duy nhất của video YouTube bạn muốn nhúng. Bạn có thể sao chép liên kết nhúng từ YouTube bằng cách nhấp vào nút "Chia sẻ" dưới video và sau đó chọn "Nhúng".

#https://matplotlib.org/stable/plot_types/basic/scatter_plot.html
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('_mpl-gallery')

# make the data
np.random.seed(3)
sequence = [7,10,13,16,18,19,20,21,22,23,25,35,44]
x = np.array(sequence)
y = 4 + np.random.normal(0, 1, len(x))
sizes = np.random.uniform(30, 80, len(x))
colors = np.random.uniform(30, 80, len(x))

indices = np.argsort(sizes)[-10:]
x = x[indices]
y = y[indices]
sizes = sizes[indices]
colors = colors[indices]

# set the figure size
fig = plt.figure(figsize=(8, 8))  # Adjust the width and height as needed

# plot
ax = fig.add_subplot(111)
ax.scatter(x, y, s=sizes, c=colors, vmin=0, vmax=100)

ax.set(xlim=(0, 50), xticks=np.arange(1, 46, 1),
       ylim=(0, 50), yticks=np.arange(1, 46, 1))

plt.show()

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
df = pd.read_csv(r"C:\Python311\workspaces\m6B45.csv")
latest_date = '2024-02-07'
def analyze_lottery_numbers(df, latest_date):
    pd.set_option("display.max_rows", df.shape[0]+1)
    pd.set_option("display.max_columns", 60)
    numbers = ['S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08', 'S09',
               'S10', 'S11', 'S12', 'S13', 'S14', 'S15', 'S16', 'S17', 'S18', 'S19',
               'S20', 'S21', 'S22', 'S23', 'S24', 'S25', 'S26', 'S27', 'S28', 'S29',
               'S30', 'S31', 'S32', 'S33', 'S34', 'S35', 'S36', 'S37', 'S38', 'S39',
               'S40', 'S41', 'S42', 'S43', 'S44', 'S45']
    # Tạo một mảng màu tùy chỉnh với màu sắc tương phản rõ ràng
    custom_palette = ['#FF0000', '#00FF00', '#0000FF', '#FFFF00', '#FF00FF', '#00FFFF', '#FF8000', '#8000FF', '#00FF80',
                      '#808080', '#800000', '#008000', '#000080', '#808000', '#800080', '#008080', '#C0C0C0', '#FF8080',
                      '#80FF80', '#8080FF', '#FFFF80', '#FF80FF', '#80FFFF', '#FFBF00', '#BF00FF', '#00FFBF', '#A0A0A0',
                      '#BF0000', '#00BF00', '#0000BF', '#BFBF00', '#BF00BF', '#00BFBF', '#404040', '#400000', '#004000',
                      '#000040', '#404000', '#400040', '#004040', '#606060', '#400000', '#004000', '#000040', '#606000',
                      '#606040', '#004060', '#808080', '#004000', '#000040', '#400040']
    plt.figure(figsize=(12, 10))
    for i, number in enumerate(numbers):
        sns.scatterplot(data=df, y='Date', x=number, color=custom_palette[i], label=number)
    plt.grid()
    # Tạo biểu đồ màu sắc như thanh màu sắc bên cạnh biểu đồ chính
    color_legend = [plt.Line2D([0], [0], marker='o', color='w', markerfacecolor=custom_palette[i], markersize=10) for i in range(len(numbers))]
    plt.legend(color_legend, numbers, title='Numbers', loc='lower center', bbox_to_anchor=(0.5, -0.25), ncol=9)
    plt.show()
analyze_lottery_numbers(df, latest_date)
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_61_0.png)
    



```python
#Tập hợp 135 - 136 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [38,42]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 139 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [17]
k = 0
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 141 - 143 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [3,12,14,15,32,34,36]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 145 - 146 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [2,9,26,29,39,43,45]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 148 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [8]
k = 0
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 150 - 155 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [11,21,23,25,28,31,33,40,41]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 158 - 161 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [1,6,13,16,18,20,22,27,35]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 165 - 170 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [4,5,7,10,24,30,37]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)

#Tập hợp 178 scores:
import random
def choose_random_numbers(sequence, k):
    sorted_sequence = sorted(sequence)  # Sắp xếp dãy số theo thứ tự tăng dần
    random_numbers = random.sample(sorted_sequence, k)  # Chọn ngẫu nhiên k số từ dãy số đã sắp xếp
    return random_numbers
sequence = [19,44]
k = 1
random_numbers = choose_random_numbers(sequence, k)
print(random_numbers)
```

    [42]
    []
    [14]
    [39]
    []
    [33]
    [6]
    [37]
    [19]
    


```python
[38 ít thay đổi][17][15 it thay doi][2][8][28 it thay doi][35][10 it thay doi][44]
#3:[38 ít thay đổi][17][36][29][8][41][20][10 it thay doi][19]
 [42][][15 it thay doi][29][][31][20][24][44]
#7: [42][][14][2][8][28 it thay doi][22][10 it thay doi][19]
#9:[38 ít thay đổi][17][12][43][][23][6 it thay doi][24][44]
#11:[42][17 khong dung do duy nhat][14][39][8 khong dung do duy nhất][33][6 it thay doi][37 ít thay đổi][19]
```


```python
import heapq

class Node:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None

def node_tree(node):
    pq = []
    
    # Chèn các nút vào Priority Queue
    def insert_nodes(node):
        if node is None:
            return
        heapq.heappush(pq, node.value)
        insert_nodes(node.left)
        insert_nodes(node.right)
    
    insert_nodes(node)
    
    # Xóa các nút từ Priority Queue và đặt lại vào cây
    def sort_nodes(node):
        if node is None:
            return
        node.value = heapq.heappop(pq)
        sort_nodes(node.left)
        sort_nodes(node.right)
    
    sort_nodes(node)
```


```python
import pandas as pd
from sklearn.linear_model import LogisticRegression

# Đọc dữ liệu từ file CSV
df = pd.read_csv(r"C:\Python311\workspaces\m6b45_s1.csv")

# Chọn các cột cần sử dụng cho việc dự báo
features = ['S45']
target = ['id']

# Xây dựng mô hình hồi quy logistic
model = LogisticRegression()
model.fit(df[features], df[target])

# Dự báo khả năng S1 tăng lên 106 hoặc 107 cho các ngày tiếp theo
future_dates = ['68', '69','70','71']
X_future = pd.DataFrame({'S45': [147,148,149,150]})

predictions = model.predict(X_future)

# In kết quả dự báo
for date, prediction in zip(future_dates, predictions):
    print(f'Ngày {date}: Khả năng S45 tăng lên {prediction}')
```

    Ngày 68: Khả năng S45 tăng lên 52
    Ngày 69: Khả năng S45 tăng lên 53
    Ngày 70: Khả năng S45 tăng lên 53
    Ngày 71: Khả năng S45 tăng lên 53
    

    C:\Python311\Lib\site-packages\sklearn\utils\validation.py:1183: DataConversionWarning: A column-vector y was passed when a 1d array was expected. Please change the shape of y to (n_samples, ), for example using ravel().
      y = column_or_1d(y, warn=True)
    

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
df = pd.read_csv(r"C:\Python311\workspaces\m6b45_s1.csv")

# Gọi hàm QCM và lưu kết quả vào biến ratings và colors
ratings, colors = qcm_rectangle(df)

# Vẽ biểu đồ
plt.figure(figsize=(10, 6))
plt.bar(range(1, 46), ratings, color=colors)
plt.xlabel('Số')
plt.ylabel('Rating')
plt.title('Biểu đồ rating của các số từ S1 đến S45')
plt.show()
```


    
![png](https://raw.githubusercontent.com/PhDLeToanThang/BA_DA_CI-CD_copilot/main/images/output_67_0.png)
    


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
