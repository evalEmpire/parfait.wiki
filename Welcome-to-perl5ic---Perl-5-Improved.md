perl5ic is a fork of [Perl 5](http://www.perl.org/) which improves the language while being fully backwards compatible.  It [improves](/wiki/Welcome-to-perl5ic---Perl-5-Improved/) on Perl 5 by embracing the concepts of objects and exceptions to make simple questions have simple answers.

* Everything is an object (ie. you can call methods on anything).
* Exceptions for core functions (ie. no more having to write "or die").
* Function signatures (ie. `func foo($this, $that) { ... }` ).
* Extended core API.

Here's an example of writing a timestamp to a file in perl5ic.

    use perl5i::2;

    func timestamp($file) {
        open( my $fh, ">", $file );

        say $fh localtime->iso8601;

        return;
    }
