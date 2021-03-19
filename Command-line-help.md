## Command-line help

---- XElevate Help ---------------------------------------------------  
  
 Extended elevate V0.08c  
 Lets programs run in elevated mode or 'Run as Administrator' mode.  
 Elevated processes do not inherit the process environment,  
 also network drives may be missing, including the one you started from  
 This program should be able to handle these issues  
  
` XElevate [param] <Executable> [Executable-Arguments]  `
  
 `XElevate paramaters:  `
  `-b  = Be Brief (Less information in the console)  `
  `-c  = Transfer the environment complete  `
        `Including: PROCESSOR_ARCHITECTURE, USERNAME  `
  `-d  = Set Debug In Elevated Environment  `
  `-e  = Transfer the environment to the elevated process  `
  `-h  = Help  (or --help or /h or /?)  `
  `-i  = Disable Launch-File Indexing  `
  `-k  = Starts the the %COMSPEC% environment variable value and  `
        `executes <Executable> in it  `
  `-m  = Start Minimized  `
  `-p  = Pause before closing the elevated process  `
  `-q  = Quet, does not show information in the console  `
  `-r  = Redirect the output to the XElevate log filev`
  `-v  = Verbose (Increase logged information)v`
  `-q  = Be quiet  `
  `-w  = Wait For Launched Process to finishv`
  `-x  = Explicitly exit the process.  `
  
 `--cv = Console verbose, Verbose towards the console  `
 `--fmd= Fix Mapped network Drive if it is missing in the elevated process  `
 `--w  = Set the wait time at the end of the elevated process  `
        `--w=0 disables the wait, --w=3 is the defailt  `
  
 Examples:  
 Display Help:  
   XElevate -h | more  
  
 Start an elevated command prompt that inherits the environment:  
   XElevate -e cmd  
  
 Start a procedure with environment transfer, minimized and wait at the end  
   XElevate -e -p -m C:\Temp\Test.bat  
   XElevate -epm C:\Temp\Test.bat  
  
 Start a procedure with environment transfer and  
 Fix Mapped network Drive if it is missing in the elevated process  
 Where -edrbwi are 6 separate single dash switches (See above)  
   %SHARED%\XElevate -edrbwi --fmd %TA_MODULE_DIR%\Apply_Mods.bat  
  
 Created by Hans van Buitenen  
 https://github.com/Hans-van-B/XElevate/wiki  
  
----------------------------------------------------------------------  