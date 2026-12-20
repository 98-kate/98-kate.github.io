---
layout: default
title: "How to Approach an Assignment"
date: 2026-12-19
---

This semester I realized that many students are not taught how to approach a programming problem, which is why many may feel overwhelmed and rely on tools like AI. 
This post will attempt to describe an approach to hopefully make the process feel more approachable for students.

## The Art of Programming
In the age of Artificial Intelligence, it seems being a _good_ programmer is a lost art. Students seem to focus only on the results, and rarely think about 
whether or not the steps taken to get to said results is something that is good, readable, and robust. I have heard talks about visitors coming to speak 
about "prompt coding" which intends on having students _only_ worry about the solution instead of how to achieve it. To me, that is utter nonsense. 
How can you understand whether or not your solution is true and correct if you don't understand how you got there? Are you willing to be legally responsible 
for something that at best doesn't work, and at worst will destroy?

Before I became a programmer, I was an artist. Like many others, I am able to see the beauty in this mechanical industry. There is a lot to admire with well-written, 
formatted code. There is and always has been an undeniable connection between STEM and the arts and humanities. To ignore this primordial entanglement is to sever 
the umbilical cord from inside the womb. 

Before Larry Wall developed the programming language Perl, he was a linguist. Before Margaret Hamilton was a Software Engineer, she was a mathematician who also studied 
philosophy. Paul Graham pursued philosophy and painting before creating a name for himself in Computer Science. Many of your professors are electrical engineers, historians, 
and mathematicians. Courses such as User Interfaces cover psychology, Steganography with sensory perception, Natural Language Processing with linguistics, etc. You get the point! <br>

---

### What is Programming?
Programming is communication between man and the machine. A programmer writes instructions for the machine to follow. Before you can do that though, you must analyze the problem.

### Planning Before Programming
<ol type="I">
  
 <li><strong>Defining the Problem</strong></li>
  The problem (or goal of your assignment) must be thoroughly understood. If you do not even know what you're trying to achieve, then
  figuring out how to begin is pretty difficult. You should identify the things you DO know about the task:
  <ul>
  <li>Write a brief description of the problem the program will be written to solve. Do you understand the goal of the assignment?</li>
  <li>List down all the input the program requires, any data provided.</li>
  <li>List the output that the program is expected to produce.</li>
 </ul>
  The goal is to produce a summary that specifies the kind of input, processing, and output needed for our program.<br> <br>
  
  <li><strong>Planning the Solution</strong></li>
  Two ways to do this is to either illustrate a flowchart or write pseudocode (or both!) The point is to not overwhelm yourself
  with technical jargon and a language you may be new to, but to break down what is needed in more digestible, human-readable steps.<br> <br>
  Example: Find the sum of all the multiples of 3 or 5 below 1000. <br>
  <img src="/assets/img/flowchart.png" alt="Flowchart">
   <br> <br>
  
  <li><strong>The solution process is described step by step</strong></li>
  Write the program one piece at a time. Break down one problem into many smaller, easier to digest problems. <br> <br>

  <li><strong>The algorithm is programmed and the program is tested</strong></li>
  <strong>Remember one important rule: KISS</strong><br>
  This can be interpreted as "Keep it simple and stupid" or, my favorite, "Keep it simple, stupid!" DON'T jump into using complex methods right away! 
  Some students will think they need to write the program all at once. Don't do this! <br> <br>
  One important lesson I've learned from one of my favorite professors is: "Make sure it works first, then have fun with it." Hardcode everything 
  in the beginning, even if you know there's a better way. This is best if you're new to a language so you can see how data changes throughout each 
  instruction. For every small change you do, save and compile your code to see how said changes impact the output of your program. <br> <br>
  Once it works, THEN go back and start asking yourself how you can improve the efficiency of your code.<br>
  Again, as the engineers say: "Get it working first!" Computer scientists do not always listen to this advice.
  <br>
  <strong>Some debugging tips:</strong>
  <ul>
  <li>Desk-checking: If you run it and discover several errors- don't panic! Just start from the beginning and mentally trace the logic
    of your code. Follow it step by step, saying everything out loud if it helps. Computers communicate in a literal manner. At the end of the day,
    everything is just 0 and 1/on-off/true-false/etc. Do not overthink it. The computer processes your instructions line-by-line. It cannot make assumptions,
    it cannot think ahead, it cannot read your mind. Sometimes this is difficult to grasp for students, so that's why I always tell people about KISS!
    As a chronic over-thinker, it really does help.</li>
  <li>If you run your program and are met with a list of errors and warnings, do not panic. Scroll up to the very first error on the list, and go from there.
    This is because one error in the beginning can be responsible for a cascading issue and fixing that one will considerably shrink this list. Sometimes the
    error won't be on that exact line- if it's a fatal error (seg-fault, unhandled exception, etc) then that's still enough to figure out where you may have went
    astray in your code. That is the place where your program recognized something's wrong, and forcefully terminated itself. Start there, and work your way UP.</li>
   </ul>
 <br>
  You should be writing your documentation as you write your program. "Writing good documentation is good writing."
  Think about who will be reading your documentation, what they need to know, and how you can teach that to them.
  Maybe that person is you. It is common for a programmer to neglect implementing proper documentation, come back 
  to a project months later, and have to figure out what on earth they wrote and why.
 <ul>   
 <li>Write self-explanatory code.</li>
 <li>Don't document code except in the places that you cannot make it clear.</li>
</ul>
<br>
  <strong>What is self-explanatory code?</strong>
  <br>
  It means to write code knowing that someone else will have to read it. An example of someone who doesn't follow this
  rule is one who uses bad variable names such as:
<pre><code class="language-c">int a = 2;
</code></pre>
  
  OR
  
<pre><code class="language-c">void b(y, x) {
      ..
  }
</code></pre>
  
  Don't do that. <br>
  
  Self-explanatory code is also choosing a solution that is straightforward, even if you can do
  something else that might be better. You will at times have to choose between readability and efficiency.
  AKA sacrificing small optimizations that obfuscate the code. <br>
  This documentation can be things like:
  <ul>
  <li>Description of the problem the program was written to solve.</li>
  <li>Approach used to solve the problem.</li>
  <li>The program's requirements to operate; language used, peculiar compilation information or syntax, where input is.</li>
  <li>Any features you weren't able to include as well as known bugs to report. If a feature you implemented doesn't work properly, you should note that.</li>
  </ul>
  <br>
  The last two may be best for more professional settings, but it would still be good practice regardless.
  <br>
  Good documentation is also <strong>NOT</strong> useless comments such as:   
<pre><code class="language-c">
    // variables
    int hour = 3;
    int minute = 43;
</code></pre>
  
  <p>Everyone who has taken Programming I knows these are variables. Do not state the painfully obvious.
  One tip I also like to tell students who struggle to write good comments is view your comments as your notebook. Take notes in your program.
  If you're using a function for the first time, write the syntax and a brief explanation of it.
  <br>
  Example: </p>
    
<pre><code class="language-c">
  /** SYNTAX: FILE * fopen(const char * fileName, const char * mode);
    * fileName -> name of the file to open, mode -> string specifying the access type (R/W/A) and format (TXT/BINARY) */
    int main() {
      FILE * fileName;
      if ((fileName = fopen("example.txt", "r")) == NULL) {
        printf("ERROR: Failed to open the file.");
        return 1;
    } </code></pre>
    
</ol>
