### My project uses Perl 5, how do I switch to Piledriver?

Currently there is no stable release, but you can download, compile and install Piledriver just like Perl 5.

Your existing Perl 5 code will run normally on Piledriver. If it doesn't, [please let us know](https://github.com/evalEmpire/piledriver/issues/new). You can convert your code to use Piledriver features (once we have some) a piece at time using the lexical `use piledriver` pragma.

### What's the relationship to Perl 5?

Piledriver is a 100% backwards compatible fork of Perl 5.

This is a complete fork, code and community. We aim to provide a faster track for aggressive changes than the existing Perl 5 development process allows. Patches may be sent upstream to Perl 5. Piledriver will update from stable releases of Perl 5.

### What's the relationship to Perl 6?

There isn't one.  Not formally.  We'll just steal ideas.

### Why not instead switch to $other_language?

Piledriver is for people who like Perl 5, for whatever reason.  They'd just like an improved Perl 5.  It is also for people and projects who must work with Perl 5.

### Isn't this going to split effort in the Perl community?

We believe there are a great many excellent people who love Perl, and would like to contribute to Perl, but do not wish to go through the existing Perl 5 development process.  We intend to attract that population rather than from the existing Perl 5 core developers, but they're welcome too.

### Will Piledriver be backwards compatible with new versions of Perl 5?

Yes.

### What about XS compatibility?

As we get more aggressive with our changes that's going to be trickier, XS has *a lot* of undocumented beahviors. We may choose to patch critical CPAN modules that rely on undocumented XS features, as well as adding to XS porting mechanisms such as Devel::PPPort, than preserve them.

### How will you maintain backwards compatibility with Perl 5 while adding features?

Piledriver features will be turned on using a mechanism similar to the `use v5.xx` pragma used by Perl 5.

### Will Piledriver fork CPAN?

No, there's no plans for that.  Modules which depend on Piledriver will have some way to indicate that compatible with CPAN tools.

### Is there a mailing list or IRC channel?

Piledriver will improve on Perl 5 by experimenting with different community tools.  There will be some sort of forum and chat system.  It's not likely to be IRC or a mailing list.  For now it's just Github.

### What's going to happen to perl5i, the CPAN module?

perl5i::2 will remain.  Future development is yet to be determined.

### Will Piledriver include $feature?

It will if [you propose it](https://github.com/evalEmpire/perl5ic/issues/new) and somebody makes it happen. A feature which is already implemented as a successful CPAN module has the best chance.

### Why the name Piledriver?

It's a placeholder.

The idea is working in Perl 5 is like building on sand. You need to load dozens of CPAN modules to turn Perl 5 into a solid language for development like you have to drive piles deep into the Earth before you can build on sand. Piledriver aims to do that work for you so that out of the box you can just start coding.