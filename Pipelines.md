# CRI Pipelines

## Organization

All analysis pipelines are in the main pipelines/ folder. Supporting files are in one of several sub-folders:
* <code>tools</code>: bash libraries used by the pipelines.
* <code>conf</code>: REFERENCES and UTILITIES files.
* <code>utils</code>: Utility scripts for development purposes. These are referenced at various points in the documentation here. Refer to the README in that folder for more details.
* <code>lib</code>: other executables (perl, R, etc.) that are used internally by the pipelines, but not called by users.

## [[Using the pipelines]]

Each pipeline has a specific .params filename it expects to find in the working directory. If you run the pipeline without that .params file available, it will print the required and optional parameters/inputs. All pipelines have the following behavior:
1.  Read sample details from a manifest, perform all work in a work directory, and move final results files to a results directory. Correspondingly, MANIFEST, WORK_DIR, and RESULTS_DIR are required settings for all .params files.
2. Dependency check: check required inputs and software dependencies exist
3. Create job execution scripts:
   *  Pre-processing commands, to be executed first
   * Per-sample processing commands, to be executed in parallel for each sample
   * Post-processing commands, to be executed after completion of all per-sample commands
4. Submission to the queue: 1 PBS job will be created for all processing steps. The RESULTS_DIR name is used as the job name.

Click the link above for more details.

On extreme, the pipeline directory is <pre><code>/export/home/clustcrilab/internal_tools/pipelines</code></pre>I recommend you put this path in your .bash_profile to easily reference them. However, the pipelines are structured such that all software dependencies will be sourced at runtime, so there should be no specific requirements of your own linux environment to run the pipelines.

## [[Dependencies]]

Software dependencies are organized as modules ("module load...") and listed in the UTILITIES file in the pipelines directory; these are sourced at execution time by the pipelines. Commonly used reference databases are listed in the REFERENCES file in the pipelines directory, which allows you to conveniently refer to all relevant database types that may be needed for a pipeline. However, you can also specify your own database in the .params file used by a pipeline. Click the link above for more details.

## [[Pipelines]]

Click the link for a complete list of pipelines.

## [[Pipeline development]]

We follow a standard coding format for pipelines. All are written in bash. General pipeline setup and execution functions that are used by all pipelines are in tools.sh (in the pipelines directory); this is maintained by Mark.

Please make use of the tools in utils/ during pipeline development.
* <code>clone_pipeline</code> will make a local copy of the pipeline libraries so that you can tinker without disrupting the production pipeline environments.
* <code>merge_pipeline.sh</code> will copy the local copy back to the production one, and update environments appropriately.
* <code>tool_list.sh</code> will show you which tool wrappers have already been written, so that you don't duplicate efforts of others.

Wrappers for specific programs that may be used by any number of pipelines are in mark_tools.sh (and george_tools.sh, arden_tools.sh, vincent_tools.s, pinal_tools.sh), and maintained by the individual named in the file. Use existing wrappers if they are available, or else create new ones in a *_tools.sh file that you maintain. If an existing wrapper is missing functionality that you need, consult with its author. You may use the <code>tool_list.sh</code> to preview which tools are available. If run without any arguments, it will print a list of all tool functions in the various *_tools.sh files. If run with the name of a specific tool function, it will print the code for that specific function.

Modules for software dependencies are also maintained in a separate folder (refer to the description of the UTILITIES file in [[Dependencies]]).

Click the link above for more details.




