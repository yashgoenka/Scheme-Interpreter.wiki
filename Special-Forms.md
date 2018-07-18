# Special Forms

<h2 id="special-forms">Special Forms</h2>


<p>In all of the syntax definitions below, <code>&lt;x&gt;</code> refers to a required element <code>x</code>
that can vary, while <code>[x]</code> refers to an optional element <code>x</code>. Ellipses
indicate that there can be more than one of the preceding element.</p>


<h3 id="student-level">Student Level</h3>


<p>The following special forms are included in all versions of 61A Scheme.</p>


<h4 id="define"><strong><code>define</code></strong></h4>


<pre><code>(define &lt;name&gt; &lt;expression&gt;)</code></pre>

<p>Evaluates <code>&lt;expression&gt;</code> and binds the value to <code>&lt;name&gt;</code> in the current
environment. <code>&lt;name&gt;</code> must be a valid Scheme symbol.</p>

<pre><code>(define (&lt;name&gt; [param] ...) &lt;body&gt; ...)</code></pre>

<p>Constructs a new lambda procedure with <code>param</code>s as its parameters and the <code>body</code>
expressions as its body and binds it to <code>name</code> in the current environment.
<code>name</code> must be a valid Scheme symbol. Each <code>param</code> must be a unique valid Scheme
symbol. At the staff level and above, <code>(&lt;name&gt; [param] ...)</code> can be dotted, with
a variable number of excess arguments bound as a list to the symbol after the
dot. This shortcut is equivalent to:</p>

<pre><code>(define &lt;name&gt; (lambda ([param] ...) &lt;body&gt; ...))</code></pre>

<p>However, some interpreters may give lambdas created using the shortcut an
intrinsic name of <code>name</code> for the purpose of visualization or debugging.</p>


<h4 id="if"><strong><code>if</code></strong></h4>


<pre><code>(if &lt;predicate&gt; &lt;consequent&gt; [alternative])</code></pre>

<p>Evaluates <code>predicate</code>. If true, the <code>consequent</code> is evaluated and returned.
Otherwise, the <code>alternative</code>, if it exists, is evaluated and returned (if no
<code>alternative</code> is present in this case, the return value is undefined).</p>


<h4 id="cond"><strong><code>cond</code></strong></h4>


<pre><code>(cond &lt;clause&gt; ...)</code></pre>

<p>Each <code>clause</code> may be of the following form:</p>

<pre><code>(&lt;test&gt; [expression] ...)</code></pre>

<p>The last <code>clause</code> may instead be of the form <code>(else [expression] ...)</code>, which
is equivalent to <code>(#t [expression] ...)</code>.</p>

<p>Starts with the first <code>clause</code>. Evaluates <code>test</code>. If true, evaluate the
<code>expression</code>s in order, returning the last one. If there are none, return what
<code>test</code> evaluated to instead. If <code>test</code> is false, proceed to the next <code>clause</code>.
If there are no more <code>clause</code>s, the return value is undefined.</p>


<h4 id="and"><strong><code>and</code></strong></h4>


<pre><code>(and [test] ...)</code></pre>

<p>Evaluate the <code>test</code>s in order, returning the first false value. If no <code>test</code>
is false and there are no more <code>test</code>s left, return <code>#t</code>.</p>


<h4 id="or"><strong><code>or</code></strong></h4>


<pre><code>(or [test] ...)</code></pre>

<p>Evaluate the <code>test</code>s in order, returning the first true value. If no <code>test</code>
is true and there are no more <code>test</code>s left, return <code>#f</code>.</p>


<h4 id="let"><strong><code>let</code></strong></h4>


<pre><code>(let ([binding] ...) &lt;body&gt; ...)</code></pre>

<p>Each <code>binding</code> is of the following form:</p>

<pre><code>(&lt;name&gt; &lt;expression&gt;)</code></pre>

<p>First, the <code>expression</code> of each <code>binding</code> is evaluated in the current frame.
Next, a new frame that extends the current environment is created and each
<code>name</code> is bound to its corresponding evaluated <code>expression</code> in it.</p>

<p>Finally the <code>body</code> expressions are evaluated in order, returning the evaluated
last one.</p>


<h4 id="begin"><strong><code>begin</code></strong></h4>


<pre><code>(begin &lt;expression&gt; ...)</code></pre>

<p>Evaluates each <code>expression</code> in order in the current environment, returning the
evaluated last one.</p>


<h4 id="lambda"><strong><code>lambda</code></strong></h4>


<pre><code>(lambda ([param] ...) &lt;body&gt; ...)</code></pre>

<p>Creates a new lambda with <code>param</code>s as its parameters and the <code>body</code> expressions
as its body. When the procedure this form creates is called, the call frame
will extend the environment this lambda was defined in.</p>


<h4 id="mu"><strong><code>mu</code></strong></h4>


<pre><code>(mu ([param] ...) &lt;body&gt; ...)</code></pre>

<p>Creates a new mu procedure with <code>param</code>s as its parameters and the <code>body</code>
expressions as its body. When the procedure this form creates is called, the
call frame will extend the environment the mu is called in.</p>


<h4 id="quote"><strong><code>quote</code></strong></h4>


<pre><code>(quote &lt;expression&gt;)</code></pre>

<p>Returns the literal <code>expression</code> without evaluating it.</p>

<p><code>&#x27;&lt;expression&gt;</code> is equivalent to the above form.</p>


<h4 id="delay"><strong><code>delay</code></strong></h4>


<pre><code>(delay &lt;expression&gt;)</code></pre>

<p>Returns a promise of <code>expression</code> to be evaluated in the current environment.</p>


<h4 id="cons-x2d-stream"><strong><code>cons&#x2d;stream</code></strong></h4>


<pre><code>(cons&#x2d;stream &lt;first&gt; &lt;rest&gt;)</code></pre>

<p>Shorthand for <code>(cons &lt;first&gt; (delay &lt;rest&gt;))</code>.</p>


<h3 id="staff-level">Staff Level</h3>


<p>The staff level includes all of the special forms above, plus these.</p>


<h4 id="define-x2d-macro"><strong><code>define&#x2d;macro</code></strong></h4>


<pre><code>(define&#x2d;macro (&lt;name&gt; [param] ...) &lt;body&gt; ...)</code></pre>

<p>Constructs a new macro procedure with <code>param</code>s as its parameters and the <code>body</code>
expressions as its body and binds it to <code>name</code> in the current environment.
<code>name</code> must be a valid Scheme symbol. Each <code>param</code> must be a unique valid Scheme
symbol. <code>(&lt;name&gt; [param] ...)</code> can be dotted, with a variable number of excess
arguments bound as a list to the symbol after the dot.</p>


<h4 id="set"><strong><code>set!</code></strong></h4>


<pre><code>(set! &lt;name&gt; &lt;expression&gt;)</code></pre>

<p>Evaluates <code>expression</code> and binds the result to <code>name</code> in the first frame it can
be found in from the current environment. If <code>name</code> is not bound in the current
environment, this causes an error.</p>


<h4 id="quasiquote"><strong><code>quasiquote</code></strong></h4>


<pre><code>(quasiquote &lt;expression&gt;)</code></pre>

<p>Returns the literal <code>expression</code> without evaluating it, unless a subexpression
of <code>expression</code> is of the form:</p>

<pre><code>(unquote &lt;expr2&gt;)</code></pre>

<p>in which case that <code>expr2</code> is evaluated and replaces the above form in the
otherwise unevaluated <code>expression</code>.</p>

<p><code>`&lt;expression&gt;</code> is equivalent to the above form.</p>


<h4 id="unquote"><strong><code>unquote</code></strong></h4>


<p>See above. <code>,&lt;expr2&gt;</code> is equivalent to the form mentioned above.</p>


<h4 id="unquote-x2d-splicing"><strong><code>unquote&#x2d;splicing</code></strong></h4>


<pre><code>(unquote&#x2d;splicing &lt;expr2&gt;)</code></pre>

<p>Similar to <code>unquote</code>, except that <code>expr2</code> must evaluate to a list, which is
then spliced into the structure containing it in <code>expression</code>.</p>

<p><code>,@&lt;expr2&gt;</code> is equivalent to the above form.</p>


<h3 id="web-level">Web Level</h3>


<p>The web level does not contain any special forms beyond what is in the staff
level, though certain primitives do not evaluate their arguments and thus
behave like special forms.</p>