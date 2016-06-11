This is the wiki for Quantum Marble Maze, a game with quantum mechanical behaviour, which can currently be played (if you don't mind running Java in Firefox on Windows) at http://tropic.org.uk/~crispin/quantum/

As you may guess from its appearance here, QMM is now open source.  

I apologise in advance for the patches where the code is kludgy.  Any questions on what's going on, please feel free to ask.  Any general tips on writing better code, I'm receptive - as sole developer at work I haven't had a code review ever!  (Though I wouldn't bother commenting on obvious refactors of certain classes - I know some could use one - but the project isn't going to stay in Java anyway.  It was thrown together quickly and I took the approach of only refactoring when I needed to add functionality or debug).  

If you want to drop me a line please do so at zcrispin0.quantum@tropic.org.uk

Though we could do with a mailing list.

# Where to take it next?

The consensus overwhelmingly seems to be that it should be rewritten in Javascript for better usability.  This is probably a good first step.

It’s not really up to me what happens to it any more, though if you’re feeling charitable I would quite like to end up with a Javascript port of the original game before we all disappear down the garden of forking paths ;)  

With my Oscillicraft hat on I’m fine with (and keen for) my music to continue being used, too, but it may not be to everyone’s taste so that should be a community decision.

# Further thoughts

For the interested, here follows a short braindump on how the quantum part of this game could be improved.

Beyond porting to JS, the first and most worthy thing to do with this code would be speed up the quantum computation.  Faster computation would allow for more interesting level designs.  A defining feature of QMM version 1 is that uncertainty dominates – the particles spread out fast.  The faster the simulation, the bigger a simulation we can make, which means we can “zoom out” more from the Planck length.  This would allow

1.	levels with more particle-like behaviour
2.	levels with multiple particles (see note below)

JS offers SIMD libraries now, which will speed up the computation.  But there are other ways of getting faster too.  If you can make use of OpenGL it would likely be faster again on GPU.  

A final option for increasing the speed is to change the algorithm.  The current method is explicit, but I believe an implicit one can be faster.  I saw some benchmark data somewhere that showed this, bur can’t find it now, sorry.  These two SE posts make a good starting point:

http://physics.stackexchange.com/questions/138823/turning-a-finite-difference-equation-into-code-2d-schrodinger-equation

http://scicomp.stackexchange.com/questions/10876/are-there-simple-ways-to-numerically-solve-the-time-dependent-sch%c3%b6dinger-equatio/10880#10880

# Educational value

The HN thread has some good points from some users https://news.ycombinator.com/item?id=11813473

# Multiple particles

If you haven’t already, it’s worth reading my comments on this blog first
https://linkingideasblog.wordpress.com/2016/04/25/learning-quantum-mechanics-the-easy-way/

For gameplay purposes it would be possible to simulate multiple particles with O(n) complexity by making the particles non-interacting, *except* at a specific point in time or space.  This needs creation of some new gameplay device.  For example:

1.	Less interesting: particles are released if a trap or suchlike is triggered.  This isn’t really faithful to QM as it implies wavefunction collapse, so I don’t like it.

2.	How about a counter which counts down, and when it reaches zero, a new particle is created with wavefunction determined by the wavefunction of the first particle.  The two wavefunctions are entangled, but continue to evolve independently after the instant of interaction. Possibilities could be kept to a minimum by having only two possibilities for the 2nd particle depending on whether the first was in zone A or B.  Thus there are only four wavefunctions to simulate: two particles times two states.  To visualise I would suggest assigning a different colour to each entangled state, and within that state, having the two particles be the same colour.  The user can probably distinguish between them on the screen as they’ll be in different places, for a while at least. 

3.	If you really get multiple order-of-magnitude speedups it might *just* be possible to simulate two continuously interacting entangled particles on a very small level.  To visualise I’d still recommend one colour per state, but with some sort of hill climbing simplification algorithm to only display the n most likely sufficiently different states.

# License

Due to popular request I’m open sourcing this project as of now.  So please do run off and do what you will with it!
The code is released under GNU General Public License v3, with an extra term added:

> Derivative works must display the following list of credits at an appropriate point during the running of the executable.  In version 1 this happens on the game menu and game end screen but any reasonable variation is fine.  Other contributors are invited to add themselves to this list (both in-game and in this license) as appropriate.

> “Original concept & development: Crispin Cooper”

The level designs, graphics, music and embedded sounds are released under CC Attribution-NonCommercial-ShareAlike 4.0 Intl.

Note that levels with the NASA backdrop must also comply with CC Attribution as they currently do, and the Exo-Bold font is covered by the SIL Open Font License v1.10.
