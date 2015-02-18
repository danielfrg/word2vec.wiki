Hi Daniel,  I'm trying to install word2vec and I've tried the following:

pip install -i https://pypi.binstar.org/pypi/simple word2vec

Should also mention that I also have Anaconda installed and used conda to install gensim and tried various conda install commands but nothing seemed to work.  For example, tried:   conda install -c https://conda.binstar.org/pypi word2vec  and conda install -c https://pypi.binstar.org/pypi word2vec

I end up with the following error at the end:
"pip._vendor.requests.exceptions.HTTPError: 404 Client Error: NOT FOUND"  Would really appreciate if you could assist.  

------------------------------------------------------------
C:\Python34\Scripts\pip run on 02/18/15 01:13:24
Downloading/unpacking word2vec
  Getting page https://pypi.binstar.org/pypi/simple/word2vec/
  URLs to search for versions for word2vec:
  * https://pypi.binstar.org/pypi/simple/word2vec/
  Analyzing links from page https://pypi.binstar.org/pypi/simple/word2vec/
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.5.1/word2vec-0.5.1.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.5.1
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.5/word2vec-0.5.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.5
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.4.1/word2vec-0.4.1.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.4.1
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.2.1/word2vec-0.2.1.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.0.1a/word2vec-0.0.1a.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.0.1a
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.0.1a/word2vec-0.0.1a.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.2.2/word2vec-0.2.2.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.2.2/word2vec-0.2.2.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.2.2
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.3/word2vec-0.3.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.4/word2vec-0.4.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.4
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.2/word2vec-0.2.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.4/word2vec-0.4.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.1.1/word2vec-0.1.1.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.1.1
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.1/word2vec-0.1.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.1
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.3/word2vec-0.3.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.3
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.1/word2vec-0.1.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.2/word2vec-0.2.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.2
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.2.1/word2vec-0.2.1.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.2.1
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.0.1/word2vec-0.0.1.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Skipping link https://pypi.binstar.org/pypi/simple/word2vec/0.1.1/word2vec-0.1.1.macosx-10.5-x86_64.exe (from https://pypi.binstar.org/pypi/simple/word2vec/); unknown archive format: .exe
    Found link https://pypi.binstar.org/pypi/simple/word2vec/0.0.1/word2vec-0.0.1.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version: 0.0.1
    Skipping link https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/); not a file
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Not searching https://github.com/danielfrg/word2vec (from https://pypi.binstar.org/pypi/simple/word2vec/) for files because external urls are disallowed.
  Ignoring link https://pypi.binstar.org/pypi/simple/word2vec/0.0.1a/word2vec-0.0.1a.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/), version 0.0.1a is a pre-release (use --pre to allow).
  Using version 0.5.1 (newest of versions: 0.5.1, 0.5, 0.4.1, 0.4, 0.3, 0.2.2, 0.2.1, 0.2, 0.1.1, 0.1, 0.0.1)
  HTTP error 404 while getting https://pypi.binstar.org/pypi/simple/word2vec/0.5.1/word2vec-0.5.1.tar.gz (from https://pypi.binstar.org/pypi/simple/word2vec/)
Cleaning up...
  Removing temporary dir C:\Users\SEMANT~1\AppData\Local\Temp\pip_build_SemanticPrincess...
Exception:
Traceback (most recent call last):
  File "C:\Python34\lib\site-packages\pip\basecommand.py", line 122, in main
    status = self.run(options, args)
  File "C:\Python34\lib\site-packages\pip\commands\install.py", line 278, in run
    requirement_set.prepare_files(finder, force_root_egg_info=self.bundle, bundle=self.bundle)
  File "C:\Python34\lib\site-packages\pip\req.py", line 1197, in prepare_files
    do_download,
  File "C:\Python34\lib\site-packages\pip\req.py", line 1375, in unpack_url
    self.session,
  File "C:\Python34\lib\site-packages\pip\download.py", line 547, in unpack_http_url
    resp.raise_for_status()
  File "C:\Python34\lib\site-packages\pip\_vendor\requests\models.py", line 795, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
pip._vendor.requests.exceptions.HTTPError: 404 Client Error: NOT FOUND

