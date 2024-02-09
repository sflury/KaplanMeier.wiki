<span id="kaplanmeier-module"></span><h1>The KaplanMeier module</h1>

<p>Below is the API documentation for the Kaplan-Meier code contained here at <a href="https://github.com/sflury/KaplanMeier">sflury/KaplanMeier</a>

<dl class="py function">
<dt class="sig sig-object py" id="KaplanMeier.km_curve">
<span class="sig-prename descclassname"><span class="pre">KaplanMeier.</span></span><span class="sig-name descname"><span class="pre">km_curve</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">c</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>km_curve</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the empirical non-parametric Kaplan-Meier survival function for
a given data set, accounting for left censoring (lower limits). If data
are right censored (upper limits), convert to left censoring before use.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xN data set for which to compute the Kaplan-Meier
survival function</p>
</dd>
<dt class="field-even">c (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN array of integers or boolians indicating whether
the corresponding element of <cite>x</cite> is censored (c=1 or c=True) or
uncensored (c=0 or c=False)</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">km_x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>sorted array of <cite>x</cite> for the Kaplan-Meier curve</p>
</dd>
<dt class="field-even">km_y (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>Kaplan-Meier survival curve for <cite>x</cite></p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="KaplanMeier.km_eval">
<span class="sig-prename descclassname"><span class="pre">KaplanMeier.</span></span><span class="sig-name descname"><span class="pre">km_eval</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">c</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">x0_err</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>km_eval</p>
</dd>
<dt>Purpose:</dt><dd><p>Evaluate the empirical non-parametric Kaplan-Meier survival function for
a given data <cite>x</cite> set at some specified value <cite>x0</cite>. This evaluation
provides the quantile(s) associated with <cite>x0</cite>, which are a statistical
assessment of the null hypothesis that <cite>x0</cite> occurs within <cite>x</cite>. If the
returned value <cite>p_x</cite> is outside the range of [0.01,0.99], the null
hypothesis can be rejected with confidence. The Kaplan-Meier statistic
is unique in that it computes a survival function which accounts for
left censoring (lower limits). If data are right censored
(upper limits), the user should convert to left censoring before use.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x0 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>value at which to evaluate the Kaplan-Meier curve</p>
</dd>
<dt class="field-even">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN data set for which to compute the Kaplan-Meier
survival function</p>
</dd>
<dt class="field-odd">c (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xN array of integers or boolians indicating whether
the corresponding element of <cite>x</cite> is censored (c=1 or c=True) or
uncensored (c=0 or c=False)</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">p_x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Kaplan-Meier survival curve evaluated at <cite>x0</cite>,
indicating the probability that <cite>x0</cite> is associated with <cite>x</cite>.
Values of <cite>p_x</cite> &lt; 0.01 or &gt; 0.99 suggest rejection of the null
hypthosesis that <cite>x0</cite> occurs within <cite>x</cite>.</p>
</dd>
<dt class="field-even">p_e (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>(optional) if <cite>x0_err</cite> is provided, a 1x2 array of
uncertainties in <cite>p_x</cite> based on uncertainties in <cite>x0</cite>.
Kaplan-Meier survival curve for <cite>x</cite> is evaluated at
<cite>x0</cite>-<cite>x0_err</cite> and <cite>x0`+`x0_err</cite>, and the difference is returned.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="KaplanMeier.km_var">
<span class="sig-prename descclassname"><span class="pre">KaplanMeier.</span></span><span class="sig-name descname"><span class="pre">km_var</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">c</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">n_samp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">1000</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">method</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'boot'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">xerr</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>km_var</p>
</dd>
<dt>Purpose:</dt><dd><p>Determine the variations in the empirical non-parametric Kaplan-Meier
survival function for a given data set <cite>x</cite> at a particular value <cite>x0</cite>,
accounting for left censoring (lower limits). Variations are computed
by either Monte Carlo simulation accounting for uncertainties <cite>xerr</cite> in
<cite>x</cite> or by bootstrapping accounting for outliers in <cite>x</cite>. If data
are right censored (upper limits), convert to left censoring before use.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x0 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>value at which to evaluate the Kaplan-Meier curve</p>
</dd>
<dt class="field-even">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN data set for which to compute the Kaplan-Meier
survival function</p>
</dd>
<dt class="field-odd">c (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xN array of integers or boolians indicating whether
the corresponding element of <cite>x</cite> is censored (c=1 or c=True) or
uncensored (c=0 or c=False)</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n_samp (<em>int</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of trials to compute, recommended no less than
100. Default is 1000.</p>
</dd>
<dt class="field-even">xerr (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN array of uncertainties in <cite>x</cite>. Required if the
<cite>method</cite> keyword is set to ‘mc’ or ‘monte carlo’</p>
</dd>
<dt class="field-odd">method (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>string indicating the method to use for evalutating
variations in the Kaplan-Meier curve. Options are Monte Carlo
simulation (‘mc’ or ‘monte carlo’) to account for uncertainties
in <cite>x</cite> or bootstrapping (‘boot’ or ‘bootstrap’) to account for
outliers in <cite>x</cite>. Monte Carlo simulation requires passing 1xN
array for keyword <cite>xerr</cite>. Default is ‘boot’.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">km_med (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>median Kaplan-Meier curve value for <cite>x0</cite></p>
</dd>
<dt class="field-even">km_sig (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>16-84 uncertainties in the Kaplan-Meier curve
evaluated at <cite>x0</cite>.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>