## Known Issues

- MultiBUGS may need closing and re-opening between running different models, otherwise you may get the error message "BugsWorker.exe could not be replaced because access is denied". This is due to the Workers not being properly killed after they finish running. We hope to fix this issue soon.