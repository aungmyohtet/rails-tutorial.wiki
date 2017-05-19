https://www.alib.jp/entries/bcrypt_ext_load_error_on_ruby21x




気付いたら RubyInstaller に 2.1.4 が出ていたので、さっそく入れて試してみたところ……。

    LoadError: cannot load such file -- bcrypt_ext
    LoadError: cannot load such file -- 2.1/bcrypt_ext

とか出てくれまして。色々探してみたところ、以下のような感じで対処可能でした。

    C:\> gem install --no-ri --no-rdoc bcrypt
    C:\> cd (path to gems root)\bcrypt-3.1.7-x86-mingw32\ext\mri
    C:\(path to gems root)\bcrypt-3.1.7-x86-mingw32\ext\mri> ruby extconf.rb
    C:\(path to gems root)\bcrypt-3.1.7-x86-mingw32\ext\mri> make
    C:\(path to gems root)\bcrypt-3.1.7-x86-mingw32\ext\mri> make install
