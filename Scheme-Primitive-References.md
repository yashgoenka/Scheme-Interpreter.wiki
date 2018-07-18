# Scheme Primitives Reference
This document serves as a reference for the primitive procedures in the Scheme interpreter. Additional primitives only found in the complete interpreter are documented here.

In all of the syntax definitions below, <x> refers to a required element x that can vary, while [x] refers to an optional element x. Ellipses indicate that there can be more than one of the preceding element. It is assumed for all of these primitives that the elements represent evaluated arguments not the literal expressions typed in.



<h2 id="core-interpreter">Core Interpreter</h2>



<h3 id="apply"><code>apply</code></h3>


<pre><code>(apply &lt;procedure&gt; &lt;args&gt;)</code></pre>

<p>Calls <code>procedure</code> with the given list of <code>args</code>.</p>

<pre><code>scm&gt; (apply + &#x27;(1 2 3))
6</code></pre>


<h3 id="display"><code>display</code></h3>


<pre><code>(display &lt;val&gt;)</code></pre>

<p>Prints <code>val</code>. If <code>val</code> is a Scheme string, it will be output without quotes.</p>

<p>A new line will not be automatically included.</p>

<p>The web interpreter will concatenate multiple arguments into a single output.</p>


<h3 id="error"><code>error</code></h3>


<pre><code>(error &lt;msg&gt;)</code></pre>

<p>Raises an <code>SchemeError</code> with <code>msg</code> as it's message. If there is no <code>msg</code>,
the error's message will be empty.</p>

<p>The web interpreter will concatentate multiple arguments into a single message.</p>


<h3 id="eval"><code>eval</code></h3>


<pre><code>(eval &lt;expression&gt;)</code></pre>

<p>Evaluates <code>expression</code> in the current environment.</p>

<pre><code>scm&gt; (eval &#x27;(cons 1 (cons 2 nil)))
(1 2)</code></pre>


<h3 id="exit"><code>exit</code></h3>


<pre><code>(exit)</code></pre>

<p>Exits the interpreter. In the web interpreter, this will refresh the page
but not actually close it.</p>


<h3 id="load"><code>load</code></h3>


<pre><code>(load &lt;filename&gt;)</code></pre>

<p>Loads the contents of the file with <code>filename</code> and evaluates the code within.
<code>filename</code> must be a symbol. If that file is not found, <code>filename</code>.scm will
be attempted.</p>

<p>The web interpreter's behavior for this primitive is described in the
<a href="http://scheme.cs61a.org/help/web-primitives.html">web primitives</a> reference.</p>


<h3 id="newline"><code>newline</code></h3>


<pre><code>(newline)</code></pre>

<p>Prints a new line.</p>


<h3 id="print"><code>print</code></h3>


<pre><code>(print &lt;val&gt;)</code></pre>

<p>Prints the Scheme representation of <code>val</code>. Unlike <code>display</code>, this will include
the outer quotes on a Scheme string and will print a new line.</p>


<h2 id="type-checking">Type Checking</h2>



<h3 id="atom"><code>atom?</code></h3>


<pre><code>(atom? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a boolean, number, symbol, or nil;
false otherwise.</p>


<h3 id="boolean"><code>boolean?</code></h3>


<pre><code>(boolean? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a boolean; false otherwise.</p>


<h3 id="integer"><code>integer?</code></h3>


<pre><code>(integer? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a integer; false otherwise.</p>

<h3 id='listp'><code>list?</code></h3>

<pre><code>(list? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a well-formed list; false otherwise.
If the list has a cycle, this may cause an error or infinite loop.</p>

<pre><code>scm&gt; (list? &#x27;(1 2 3))
True
scm&gt; (list? &#x27;(1 2 . 3))
False</code></pre>


<h3 id="number"><code>number?</code></h3>


<pre><code>(number? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a number; false otherwise.</p>


<h3 id="null"><code>null?</code></h3>


<pre><code>(null? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is <code>nil</code> (the empty list); false otherwise.</p>


<h3 id="pair"><code>pair?</code></h3>


<pre><code>(pair? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a pair; false otherwise.</p>


<h3 id="procedure"><code>procedure?</code></h3>


<pre><code>(procedure? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a procedure; false otherwise.</p>


<h3 id="promise"><code>promise?</code></h3>


<pre><code>(promise? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a promise; false otherwise.</p>


<h3 id="string"><code>string?</code></h3>


<pre><code>(string? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a string; false otherwise.</p>


<h3 id="symbol"><code>symbol?</code></h3>


<pre><code>(symbol? &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is a symbol; false otherwise.</p>


<h2 id="pair-and-list-manipulation">Pair and List Manipulation</h2>



<h3 id="append"><code>append</code></h3>


<pre><code>(append [lst] ...)</code></pre>

<p>Returns the result of appending the items of all <code>lst</code>s in order into a single
well-formed list. Returns <code>nil</code> if no <code>lst</code>s. All <code>lst</code> except for the last
must be well-formed lists. If the last <code>lst</code> is not, it will be be added to the
end of a now dotted list (or just returned if it is the only <code>lst</code>).</p>

<pre><code>scm&gt; (append &#x27;(1 2 3) &#x27;(4 5 6))
(1 2 3 4 5 6)
scm&gt; (append)
()
scm&gt; (append &#x27;(1 2 3) 4)
(1 2 3 . 4)
scm&gt; (append &#x27;(1 2 3) &#x27;(4 . 5))
(1 2 3 4 . 5)</code></pre>


<h3 id="car"><code>car</code></h3>


<pre><code>(car &lt;pair&gt;)</code></pre>

<p>Returns the <code>car</code> of <code>pair</code>. Errors if <code>pair</code> is not a pair.</p>


<h3 id="cdr"><code>cdr</code></h3>


<pre><code>(cdr &lt;pair&gt;)</code></pre>

<p>Returns the <code>cdr</code> of <code>pair</code>. Errors if <code>pair</code> is not a pair.</p>


<h3 id="cons"><code>cons</code></h3>


<pre><code>(cons &lt;first&gt; &lt;rest&gt;)</code></pre>

<p>Returns a new pair with <code>first</code> as the <code>car</code> and <code>rest</code> as the <code>cdr</code></p>


<h3 id="length"><code>length</code></h3>


<pre><code>(length &lt;arg&gt;)</code></pre>

<p>Returns the length of <code>arg</code>. If <code>arg</code> is not a well-formed list, this
will cause an error.</p>


<h3 id="list"><code>list</code></h3>


<pre><code>(list &lt;item&gt; ...)</code></pre>

<p>Returns a well-formed list with the <code>item</code>s in order as its elements.</p>


<h2 id="arithmetic-operations">Arithmetic Operations</h2>


<h3 id='add'><code>+</code></h3>

<pre><code>(+ [num] ...)</code></pre>

<p>Returns the sum of all <code>num</code>s. Returns 0 if there are none. If any <code>num</code> is not
a number, this will error.</p>

<h3 id='sub'><code>&#x2d;</code></h3>

<pre><code>(&#x2d; &lt;num&gt; ...)</code></pre>

<p>If there is only one <code>num</code>, return its negation. Otherwise, return the first
<code>num</code> minus the sum of the remaining <code>num</code>s. If any <code>num</code> is not a number, this
will error.</p>

<h3 id='mul'><code>*</code></h3>

<pre><code>(* [num] ...)</code></pre>

<p>Returns the product of all <code>num</code>s. Returns 1 if there are none. If any <code>num</code> is
not a number, this will error.</p>

<h3 id='div'><code>/</code></h3>

<pre><code>(/ &lt;dividend&gt; [divisor] ...)</code></pre>

<p>If there are no <code>divisor</code>s, return 1 divided by <code>dividend</code>. Otherwise, return
<code>dividend</code> divided by the product of the <code>divisors</code>. This primitive does true
division, not floor division. <code>dividend</code> and all <code>divisor</code>s must be numbers.</p>

<pre><code>scm&gt; (/ 4)
0.25
scm&gt; (/ 7 2)
3.5
scm&gt; (/ 16 2 2 2)
2</code></pre>


<h3 id="abs"><code>abs</code></h3>


<pre><code>(abs &lt;num&gt;)</code></pre>

<p>Returns the absolute value of <code>num</code>, which must be a number.</p>


<h3 id="expt"><code>expt</code></h3>


<pre><code>(expt &lt;base&gt; &lt;power&gt;)</code></pre>

<p>Returns the <code>base</code> raised to the <code>power</code> power. Both must be numbers.</p>


<h3 id="modulo"><code>modulo</code></h3>


<pre><code>(modulo &lt;a&gt; &lt;b&gt;)</code></pre>

<p>Returns <code>a</code> modulo <code>b</code>. Both must be numbers.</p>

<pre><code>scm&gt; (modulo 7 3)
1
scm&gt; (modulo &#x2d;7 3)
2</code></pre>


<h3 id="quotient"><code>quotient</code></h3>


<pre><code>(quotient &lt;dividend&gt; &lt;divisor&gt;)</code></pre>

<p>Returns <code>dividend</code> floor divided by <code>divisor</code>. Both must be numbers.</p>

<pre><code>scm&gt; (quotient 7 3)
2</code></pre>


<h3 id="remainder"><code>remainder</code></h3>


<pre><code>(remainder &lt;dividend&gt; &lt;divisor&gt;)</code></pre>

<p>Returns the remainder that results when <code>dividend</code> is floor divided by
<code>divisor</code>. Both must be numbers. Differs from <code>modulo</code> in behavior when
negative numbers are involved.</p>

<pre><code>scm&gt; (remainder 7 3)
1
scm&gt; (remainder &#x2d;7 3)
&#x2d;1</code></pre>


<h3 id="additional-math-primitives">Additional Math Primitives</h3>


<p>The student and staff interpreters add the following additional procedures whose
behavior exactly match the corresponding Python functions in the
<a href="https://docs.python.org/3/library/math.html">math module</a>.</p>

<ul>
  <li>acos</li>
  <li>acosh</li>
  <li>asin</li>
  <li>asinh</li>
  <li>atan</li>
  <li>atan2</li>
  <li>atanh</li>
  <li>ceil</li>
  <li>copysign</li>
  <li>cos</li>
  <li>cosh</li>
  <li>degrees</li>
  <li>floor</li>
  <li>log</li>
  <li>log10</li>
  <li>log1p</li>
  <li>log2</li>
  <li>radians</li>
  <li>sin</li>
  <li>sinh</li>
  <li>sqrt</li>
  <li>tan</li>
  <li>tanh</li>
  <li>trunc</li>
</ul>


<h2 id="boolean-operations">Boolean Operations</h2>



<h3 id="general">General</h3>



<h4 id="eq"><code>eq?</code></h4>


<pre><code>(eq? &lt;a&gt; &lt;b&gt;)</code></pre>

<p>If <code>a</code> and <code>b</code> are both numbers, booleans, symbols, or strings, return true if
they are equivalent; false otherwise.</p>

<p>Otherwise, return true if <code>a</code> and <code>b</code> both refer to the same object in memory;
false otherwise.</p>

<pre><code>scm&gt; (eq? &#x27;(1 2 3) &#x27;(1 2 3))
False
scm&gt; (define x &#x27;(1 2 3))
scm&gt; (eq? x x)
True</code></pre>


<h4 id="equal"><code>equal?</code></h4>


<pre><code>(equal? &lt;a&gt; &lt;b&gt;)</code></pre>

<p>Returns true if <code>a</code> and <code>b</code> are equivalent. For two pairs, they are equivalent
if their <code>car</code>s are equivalent and their <code>cdr</code>s are equivalent.</p>

<pre><code>scm&gt; (equal? &#x27;(1 2 3) &#x27;(1 2 3))
True</code></pre>


<h4 id="not"><code>not</code></h4>


<pre><code>(not &lt;arg&gt;)</code></pre>

<p>Returns true if <code>arg</code> is false-y or false if <code>arg</code> is truthy.</p>


<h3 id="on-numbers">On Numbers</h3>


<h4 id='math-eq'><code>=</code></h4>

<pre><code>(= &lt;a&gt; &lt;b&gt;)</code></pre>

<p>Returns true if <code>a</code> equals <code>b</code>. Both must be numbers.</p>

<h4 id='lt'><code>&lt;</code></h4>

<pre><code>(&lt; &lt;a&gt; &lt;b&gt;)</code></pre>

<p>Returns true if <code>a</code> is less than <code>b</code>. Both must be numbers.</p>

<h4 id='gt'><code>&gt;</code></h4>

<pre><code>(&gt; &lt;a&gt; &lt;b&gt;)</code></pre>

<p>Returns true if <code>a</code> is greater than <code>b</code>. Both must be numbers.</p>

<h4 id='lte'><code>&lt;=</code></h4>

<pre><code>(&lt;= &lt;a&gt; &lt;b&gt;)</code></pre>

<p>Returns true if <code>a</code> is less than or equal to <code>b</code>. Both must be numbers.</p>

<h4 id='gte'><code>&gt;=</code></h4>

<pre><code>(&gt;= &lt;a&gt; &lt;b&gt;)</code></pre>

<p>Returns true if <code>a</code> is greater than or equal to <code>b</code>. Both must be numbers.</p>


<h4 id="even"><code>even?</code></h4>


<pre><code>(even? &lt;num&gt;)</code></pre>

<p>Returns true if <code>num</code> is even. <code>num</code> must be a number.</p>


<h4 id="odd"><code>odd?</code></h4>


<pre><code>(odd? &lt;num&gt;)</code></pre>

<p>Returns true if <code>num</code> is odd. <code>num</code> must be a number.</p>


<h4 id="zero"><code>zero?</code></h4>


<pre><code>(zero? &lt;num&gt;)</code></pre>

<p>Returns true if <code>num</code> is zero. <code>num</code> must be a number.</p>


<h2 id="promises-and-streams">Promises and Streams</h2>



<h3 id="force"><code>force</code></h3>


<pre><code>(force &lt;promise&gt;)</code></pre>

<p>Returns the evaluated result of <code>promise</code>. If <code>promise</code> has already been
forced, its expression will not be evaluated again. Instead, the result from
the previous evaluation will be returned. <code>promise</code> must be a promise.</p>


<h3 id="cdr-x2d-stream"><code>cdr&#x2d;stream</code></h3>


<pre><code>(cdr&#x2d;stream &lt;stream&gt;)</code></pre>

<p>Shorthand for <code>(force (cdr &lt;stream&gt;))</code>.</p>


<h2 id="turtle-graphics">Turtle Graphics</h2>



<h3 id="backward"><code>backward</code></h3>


<pre><code>(backward &lt;n&gt;)</code></pre>

<p>Moves the turtle backward <code>n</code> units in its current direction from its current
position.</p>

<p><em>Aliases: <code>back</code>, <code>bk</code></em></p>


<h3 id="begin_fill"><code>begin_fill</code></h3>


<pre><code>(begin_fill)</code></pre>

<p>Starts a sequence of moves that outline a shape to be filled.
Call <code>end_fill</code> to complete the fill.</p>


<h3 id="bgcolor"><code>bgcolor</code></h3>


<pre><code>(bgcolor &lt;c&gt;)</code></pre>

<p>Sets the background color of the turtle window to a color <code>c</code> (same rules as
when calling <code>color</code>).</p>


<h3 id="circle"><code>circle</code></h3>


<pre><code>(circle &lt;r&gt; [extent])</code></pre>

<p>Draws a circle of radius <code>r</code>, centered <code>r</code> units to the turtle's left.
If <code>extent</code> exists, draw only the first <code>extent</code> degrees of the circle.
If <code>r</code> is positive, draw in the counterclockwise direction. Otherwise, draw
in the clockwise direction.</p>

<p>The web interpreter has trouble accurately drawing partial circles.</p>


<h3 id="clear"><code>clear</code></h3>


<pre><code>(clear)</code></pre>

<p>Clears the drawing, leaving the turtle unchanged.</p>


<h3 id="color"><code>color</code></h3>


<pre><code>(color &lt;c&gt;)</code></pre>

<p>Sets the pen color to <code>c</code>, which is a Scheme string such as "red" or "#ffc0c0".</p>

<p>The web interpreter also allows <code>c</code> to be a symbol. Available named colors may
vary depending on the interpreter.</p>


<h3 id="end_fill"><code>end_fill</code></h3>


<pre><code>(end_fill)</code></pre>

<p>Fill in shape drawn since last call to <code>begin_fill</code>.</p>


<h3 id="exitonclick"><code>exitonclick</code></h3>


<pre><code>(exitonclick)</code></pre>

<p>Sets the turtle window to close when it is clicked. This has no effect on the
web interpreter. Call <code>(exit_turtle)</code> or <code>(exitturtle)</code> to close the turtle
canvas on the web.</p>

<p>This has no effect on the web interpreter, as everything is drawn immediately.</p>


<h3 id="forward"><code>forward</code></h3>


<pre><code>(forward &lt;n&gt;)</code></pre>

<p>Moves the turtle forward <code>n</code> units in its current direction from its current
position.</p>

<p><em>Alias: <code>fd</code></em></p>


<h3 id="hideturtle"><code>hideturtle</code></h3>


<pre><code>(hideturtle)</code></pre>

<p>Makes the turtle invisible.</p>

<p>This procedure has no effect on the web interpreter, as the turtle is always
invisible.</p>

<p><em>Alias: <code>ht</code></em></p>


<h3 id="left"><code>left</code></h3>


<pre><code>(left &lt;n&gt;)</code></pre>

<p>Rotates the turtle's heading <code>n</code> degrees counterclockwise.</p>

<p><em>Alias: <code>lt</code></em></p>


<h3 id="pendown"><code>pendown</code></h3>


<pre><code>(pendown)</code></pre>

<p>Lowers the pen so that the turtle starts drawing.</p>

<p><em>Alias: <code>pd</code></em></p>


<h3 id="penup"><code>penup</code></h3>


<pre><code>(penup)</code></pre>

<p>Raises the pen so that the turtle does not draw.</p>

<p><em>Alias: <code>pu</code></em></p>


<h3 id="pixel"><code>pixel</code></h3>


<pre><code>(pixel &lt;x&gt; &lt;y&gt; &lt;c&gt;)</code></pre>

<p>Draws a box filled with pixels starting at (<code>x</code>, <code>y</code>) in color <code>c</code> (same rules
as in <code>color</code>). By default the box is one pixel, though this can be changed
with <code>pixelsize</code>.</p>


<h3 id="pixelsize"><code>pixelsize</code></h3>


<pre><code>(pixelsize &lt;size&gt;)</code></pre>

<p>Changes the size of the box drawn by <code>pixel</code> to be <code>size</code>x<code>size</code>.</p>


<h3 id="rgb"><code>rgb</code></h3>


<pre><code>(rgb &lt;r&gt; &lt;g&gt; &lt;b&gt;)</code></pre>

<p>Returns a color string formed from <code>r</code>, <code>g</code>, and <code>b</code> values between 0 and 1.</p>


<h3 id="right"><code>right</code></h3>


<pre><code>(right &lt;n&gt;)</code></pre>

<p>Rotates the turtle's heading <code>n</code> degrees clockwise.</p>

<p><em>Alias: <code>rt</code></em></p>


<h3 id="screen_width"><code>screen_width</code></h3>


<pre><code>(screen_width)</code></pre>

<p>Returns the width of the turtle screen in pixels of the current size.</p>


<h3 id="screen_height"><code>screen_height</code></h3>


<pre><code>(screen_height)</code></pre>

<p>Returns the height of the turtle screen in pixels of the current size.</p>


<h3 id="setheading"><code>setheading</code></h3>


<pre><code>(setheading &lt;h&gt;)</code></pre>

<p>Sets the turtle's heading <code>h</code> degrees clockwise from the north.</p>

<p><em>Alias: <code>seth</code></em></p>


<h3 id="setposition"><code>setposition</code></h3>


<pre><code>(setposition &lt;x&gt; &lt;y&gt;)</code></pre>

<p>Moves the turtle to position (<code>x</code>, <code>y</code>) without changing its heading.</p>

<p><em>Aliases: <code>setpos</code>, <code>goto</code></em></p>


<h3 id="showturtle"><code>showturtle</code></h3>


<pre><code>(showturtle)</code></pre>

<p>Makes the turtle visible.</p>

<p>This procedure has no effect on the web interpreter, as the turtle is always
invisible.</p>

<p><em>Alias: <code>st</code></em></p>


<h3 id="speed"><code>speed</code></h3>


<pre><code>(speed &lt;s&gt;)</code></pre>

<p>Sets the turtle's animation speed to some value between 0 and 10 with 0
indicating no animation and 1-10 indicating faster and faster movement.</p>


<h2 id="mutation-staff-interpreter-only">Mutation (Staff Interpreter Only)</h2>



<h3 id="set-x2d-car"><code>set&#x2d;car!</code></h3>


<pre><code>(set&#x2d;car! &lt;pair&gt; &lt;value&gt;)</code></pre>

<p>Sets the <code>car</code> of <code>pair</code> to <code>value</code>. <code>pair</code> must be a pair.</p>


<h3 id="set-x2d-cdr"><code>set&#x2d;cdr!</code></h3>


<pre><code>(set&#x2d;cdr! &lt;pair&gt; &lt;value&gt;)</code></pre>

<p>Sets the <code>cdr</code> of <code>pair</code> to <code>value</code>. <code>pair</code> must be a pair.</p>