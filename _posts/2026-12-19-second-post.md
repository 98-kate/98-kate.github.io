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

<li><strong>Defining the problem</strong></li>

The problem/goal of the assignment must be thoroughly understood. If you don't know what you're trying to achieve, then figuring out how to begin will be difficult. The goal of the program should be summarized in 1-2 sentences, if possible. 
<br>
After that, you should identify the things you DO know about the task. This would be all the input the program requires, any additional files provided, and the output the program is expected to produce.
<br>
<br>
The goal for this step is to produce a summary that specifies the kind of input, processing, and output needed for our program. So, again:
<ul>
<li>Write a brief description of the problem the program will be written to solve. Do you understand the goal of the assignment?</li>
<li>List down all the input the program requires, any data provided.</li>
<li>List the output that the program is expected to produce.</li>
</ul>
<br>

<li><strong>Planning the solution</strong></li>

Two ways to do this is to either illustrate a flowchart or write pseudocode- or both! The point of this step is to not overwhelm yourself with technical jargon, especially if you're new to the programming language being used. We want to break down what steps are needed in a more digestible, human-readable way.
<br>
Example: Find the sum of all the multiples of 3 or 5 below 1000.
<br>
<img src="/assets/img/flowchart.png" alt="Flowchart">
<br> <br>

<li><strong>Implement the solution step by step</strong></li>

Write the program one piece at a time and remember one important rule: KISS
<br>
This can be interpreted as "Keep it simple and stupid" or my preferred interpretation "Keep it simple, stupid!"
<br>
DON'T jump into using complex methods right away. Break down one problem into many smaller, easier to digest problems. Some students will think they need to write the program all at once- don't do this! Hardcode everything in the beginning, even if you know there's a better way. Once it works, THEN go back and see where you can improve things- IF you have the time!
<br> <br>
This was an important lesson I had learned from one of my favorite professors. When writing code for a difficult project, I got ahead of myself and started telling him about all the fun stuff I was adding to the program. He told me "Well, make sure it works first. Then have fun with it." Computer Scientists do not always listen to this advice. Go ask an engineer and they'll tell you this.
<br>
<br>
Another tip is to compile and run your code after every change. Be generous with print statements to simply see how data changes as it moves through the program. This will further strengthen your understanding in what exactly is happening while your program runs.
<br> <br>
<li><strong>Test and Debug</strong></li>
It's not as scary as you think! Some debugging tips:
<br>
<ul>
<li>Try "desk-checking" - If you run your program and discover several errors- don't panic! Start from the beginning and mentally trace the logic of your code.</li> 

<li>Keep the computer's perspective in mind when debugging. Computers communicate in a literal manner. At the end of the day, everything is just 0 and 1/on-off/true-false/etc. The computer processes your instructions line-by-line. It cannot make assumptions, think ahead, or read your mind. Sometimes this is difficult for students to grasp, so that's why I push KISS so hard. As a chronic overthinker myself, it really does help.</li>

<li>Don't panic at a wall of errors. Approach them top-down. Start at the very first error listed to clear cascades; for fatal errors (e.g., segfaults, unhandled exceptions), work backwards from the failure point. This is because the error may not be on the exact line number provided. It's just where your program recognized something's wrong and then forcefully terminated itself.</li>
</ul>
<br>

<li><strong>Document, Document, Document</strong></li>

You should be writing your documentation (comment lines/blocks, notes) as you write your program.
<br>
<p style="text-indent: 2em;">"Writing good documentation is good writing."</p>

Think about who will be reading your documentation, what do they need to know about it, and how you can teach that to them. Maybe that person is you. It's common for a programmer to neglect implementing good documentation, come back to a project months later, and then have to figure out what they were doing and why. 
<br>

Documentation can be things like:
<ul>
<li>Description of the problem the program was written to solve.</li> 
<li>Approach used to solve the problem.</li> 
<li>The program's requirements to operate; language used, peculiar compilation information or syntax, where input is.</li>  
<li>Any features you weren't able to include as well as known bugs to report. If a feature you implemented doesn't work properly, you should note that.</li>  
</ul>
<br>

Here are two good rules to keep in mind when writing documentation for your program:
<ul>
<li>Write self-explanatory code</li> 
<li>Don't document code except in the places that you cannot make it clear</li> 
</ul>
<br>
<strong>What is "self-explanatory code"?</strong>
<br>
Self-explanatory code is code written knowing that someone else will have to read it. 
<br>

An example of violating this rule is using bad variable names such as:
<pre><code class="language-c">int c(a,b) {
    if (x >= 1000 && y == 0) {
        n += 1;
    }
  return 1;
}
</code></pre>

Don't do this.
<br>
Self-explanatory code is also choosing a solution that is straightforward, even if you know there's another way to write it. You will sometimes have to choose between readability and efficiency to avoid implementing small optimizations that obfuscate the code.
<br> <br>

<strong>Don't document code except in the places that you cannot make it clear</strong>
<br>
Many times I see students leave comments such as:

<pre><code class="language-c">int hour = 3; 
int minute = 43; // variables
</code></pre>

Everyone who has taken Programming I knows these are variables. Do not state the painfully obvious.
If you REALLY don't know what to put as a comment, one tip I also like to tell students is use your program as a notebook. Take notes in your program. If you're using a function for the first time, write the syntax and a brief explanation of it. 
<br>
Example: 
<br>
<pre><code class="language-c">/** SYNTAX: FILE * fopen(const char * fileName, const char * mode);
fileName -> name of the file to open, mode -> string specifying the access type (R/W/A) and format (TXT/BINARY) */
int main() {
   FILE * fileName;
   if ((fileName = fopen("example.txt", "r")) == NULL) {
       printf("ERROR: Failed to open the file.");
       return 1;
   }
}
</code></pre>
</ol>

---

## Example
<br>
I will be using a question from an old Systems final exam I obtained from another favorite professor! If you've taken Dr. Maynard, perhaps this question will be a trip down memory lane?

<pre><code class="language-c">    Write a function with the prototype:
    
       int pd2open(char * prog, char * argv[], int * fdread, int * fdwrite);
    
    which will fork and exec the program with name, prog, and with the given 
    argv array. Stdin and stdout of prog should be hooked to pipes with fdwrite 
    being set to the write end of the stdin pipe and fdread being set to the read 
    end of the stdout pipe. The function should return -1 on error and 0 otherwise. 
</code></pre>

<br>

### Defining the Problem

<p>
    
It seems a bit difficult when the question given already seems so short, right? Although it lists what functions would be used, it doesn't explicitly name the method we're using which is bidirectional IPC. In C, a standard pipe channel is unidirectional, so you cannot use a single pipe for any two-way traffic. 
<br>
With this information, one could write:

<pre><code class="language-c">/**
    * This program will implement bidirectional Inter-Process Communication using
    * two unidirectional pipes. The provided function prototype is:
    *     int pd2open(char * prog, char * argv[], int * fdread, int * fdwrite);       
    * 
    * Functionalities: fork and exec the program with name, prog, and with
    *                  the given argv array.
    *          Output: The function should return -1 on error, 0 otherwise.       **/
</code></pre>

</p>

### Planning the Solution

<p>
    
The planning process will look different for everyone. In this instance, I had to review some IPC topics before I could
design any flowchart or pseudocode. Here are some notes I made:
<ul><li>EXEC - Often necessary to create another process which uses a different program from the parent process. This is accomplished by <ins>first forking to a child and have the child invoke 
           one of the exec family functions</ins> which causes the process to be overlaid with a different executable. The parent can wait for the child even though the child is a different executable.</li></ul>
<ul><li><code>int execvp(char * szCommand, char * argv[])</code></li>
<ul><li>Executes the specified command using the command argv array.</li>
    <li>Last element of the array must be NULL to enable execvp to determine the number of arguments.</li>
    <li>argv[0] Should be the name of the command. If the command begins with a slash, it assumes the command is at the specified
        location. Otherwise, it follows the path to find it.</li></ul></ul>
<ul><li>Pipelining in C - Bash invokes pipes to accomplish pipelining. Bash invokes pipe to create a pipe, and forks a child for each command. Within each process, it <ins>invokes dup2 to redirect stdin and stdout to the pipe. Within each process, invokes an exec function to execute the command.</ins></li></ul>
<ul><li>To redirect a file descriptor to another file descriptor, use dup2.</li></ul>
<ul><li><code>int dup2 (int iFdFrom, int iFdTo)</code></li></ul>
    <ul><li>Redirects the file descriptor for iFdTo to point to the same file descriptor as iFdFrom. If the file descriptor entry for iFdTo was already open, 
            it closes that entry, then copies the entry of iFdFrom to iFdTo. dup2 returns -1 if it fails.</li></ul></ul>
<br>
This helped me figure out all the pieces I needed to begin having an idea on what to do.
</p>

### Implement Step by Step and More
<p>
There was much trial and error. I started very slow! I looked back at old slides I had saved from when I took Systems. I began figuring
out what variables I would need to define, how did that look when the professor created a pipe in his examples? How did it look when
the professor called fork()? If I could redo this attempt, I would've drawn out a visual example of how bidirectional piping works to
wrap my head around it quicker. I moreso used my comments as a way to take notes on what is happening and why we do it. Then I spent
about two hours on formatting...
<br>
I also developed some test cases to not only ensure it ran as expected (which it didn't, and I had to fix some careless mistakes), but to
also make sure it failed when it needed to. I think that's one part of testing that people often forget about-- make sure your error trapping
actually catches errors!

<pre><code class="language-c">
    /** This program will implement bidirectional Inter-Process Communication
        using two unidirectional pipes. The provided function prototype is:
            int pd2open(char * prog, char * argv[], int * fdread, int * fdwrite);
        Functions: fork and exec the program with name, prog, & given argv array.
           Output: The function should return -1 on error, 0 otherwise.          **/
    #include &lt;stdio.h&gt;
    #include &lt;unistd.h&gt;
    #include &lt;sys/types.h&gt;
    #include &lt;string.h&gt;
    #include &lt;errno.h&gt;

    void errExit(const char szFmt[], ...);

    int pd2open(char * prog, char * argv[], int * fdread, int * fdwrite) {
        int redirect_in[2], redirect_out[2];
        int piping;

        if (pipe(redirect_in) == -1) {
            errExit("Creation of redirect_in pipe failed: %s", strerror(errno));
        }

        if (pipe(redirect_out) == -1) {
            errExit("Creation of redirect_out pipe failed: %s", strerror(errno));
        }

        /** NOTE: fork() duplicates every open file descriptor, so both processes
                  will start with all four pipe ends open.                        **/
        switch(piping = fork()) {
            case -1:
                errExit("Fork failed: %s", strerror(errno));
            case 0:
                /** Unused ends are closed so child won't write to its own input
                    pipe, nor read from its own output pipe.                     **/
                close(redirect_in[1]);
                close(redirect_out[0]);

                /** STDIN_FILENO  -> redirect_in[0] (reading from the parent)
                    STDOUT_FILENO -> redirect_out[1] (sending to the parent)     **/
                if (dup2(redirect_in[0], STDIN_FILENO) == -1) {
                    errExit("stdin failed for redirect_in: %s", strrerror(errno));
                }

                if (dup2(redirect_out[1], STDOUT_FILENO) == -1) {
                    errExit("stdout failed for redirect_out" %s", strerror(errno));
                }

                /** If the streams weren't already swapped, close duplicates.    **/
                if (redirect_in[0] != STDIN_FILENO) { close(redirect_in[0]); }
                if (redirect_out[1] != STDOUT_FILENO) { close(redirect_out[1]); }
                execvp(prog, argv);
                errExit("exec failed: %s", strerror(errno));
            default:
                /** Similarly, we close the parent's unused ends. The parent
                    will not read the child's input or write to it's output.    **/
                close(redirect_in[0]);
                close(redirect_out[1]);
                /** The pipe ends only exist on the stack while pd2open() is
                    running. fdwrite is the channel used to send input to the
                    child, fdread is the channel used to read output from it.   **/
                * fdwrite = redirect_in[1];
                * fdread = redirect_out[0];
        }
        return 0;
    }
</code></pre>
</p>
