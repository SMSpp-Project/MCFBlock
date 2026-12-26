# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `MCFSolution::follow_sides()`, which moves a basic flow to the new
  deficits of the `MCFBlock` on the same spanning forest, i.e., the arcs
  strictly within their bounds, and gives nothing for a flow that is not
  basic, a direction, or when nothing moves [see `Solution::follow_sides()`];
  `MCFBlock_unit_test` checks it, with the tolerance of `FeasCfg.txt` for
  the flow of a star

### Changed

- with no Configuration, `MCFBlock::is_feasible()` checks the Constraint up to
  the relative violation `Block::DefaultFeasTol`, as the core asks, instead of
  0, i.e., the exact check, for the flows and the bounds, and so does the
  dual tolerance of `is_optimal()` for the reduced costs

- the makefiles give the shared library of the module by default, a DLL on
  Windows, as CMake does, and its objects with `SMSppSTATIC` [see
  `lib/makefile-shared` of SMS++]

- the library is kept in whoever links it by a source that calls its
  `SMSpp_force_load_` function, the tests and the tools take the static
  libraries whole by the `WHOLE_ARCHIVE` feature of CMake and copy the DLLs
  next to them only where there are any, and the installed run-time path is
  the one of `smspp_install_rpath()`, with no test on the system or on the
  compiler [see `SMSppModule.cmake` of SMS++]; CMake 3.24 or later is needed

- the batteries and the scripts that write the data are run by the `bash`
  that `SMSpp_BASH` finds, with the testers named by `$<TARGET_FILE>`, on
  every system

### Fixed

- a change of the weights of the `Block` [see
  `Block::set_objective_weight()`] is passed on as one that changes no data:
  its `BlockWeightMod` reached `guts_of_add_Modification()` as an abstract
  `Modification`, which threw as not supported; the unit test changes the
  weights of an `MCFBlock` with a `Solver` attached

- the physical `MCFBlockMod` of type `eRmvArc` says that it removes
  Variable and Constraint and changes the coefficients and the Objective
  [see `MCFBlockMod::changes_of()`], instead of saying nothing of what it
  changes, and `MCFSolution::adapts()` says that a `MCFSolution` follows the
  physical Modification only, so that the global pool of a `LagBFunction`
  drops the flows of the removed arcs [see
  `MCFSolution::drop_physical_values()`] instead of deleting the entry at
  the abstract removal of their Variable

- `MCFBlock` keeps in view `Block::load( const std::string & , char )`,
  which its `load()` from memory hid

- `MCFBlock::print()` gives the number of the arcs there are, `get_NArcs()`,
  instead of the room for them, `get_MaxNArcs()`, which is also given when
  it is larger; the exception of `is_sol_feasible()` names that method

## [0.9.0] - 2026-11-16

### Changed

- the dual values of the flow conservation and bound Constraint follow the
  convention of `RowConstraint` (for a minimization problem, the
  coefficient of the constraint in the Lagrangian function), which is the
  opposite of that of the network flow literature: `get_pi()`, `set_pi()`,
  `get_rc()` and `set_rc()` keep giving and taking the potentials and the
  reduced costs with the latter signs, and change the sign of what the
  Constraint store, while `dual_feasible( , true )` reads the Constraint
  with the former; the potentials that a general-purpose LP solver writes
  were seen by `get_pi()` with the opposite sign of those of `MCFSolver`
  and `MCFLemonSolver`, and the optimal dual solutions of the former were
  not dual feasible for `dual_feasible()` and `is_optimal()`

### Fixed

- `MCFBlock::static_initialization()` registers the methods only at its first
  call, as `Block::static_initialization()` recommends, the method being
  called again for each derived class that does not redefine it

- `dmx2nc4` uses `smspp_terminate()` of the core, with which it aborts with a
  message when `std::terminate()` is called with no exception, e.g., by the
  destructor of a `std::thread` that can still be joined, where rethrowing
  the null exception crashed

- the installed module `smspp.mcfblock` could not be imported, since its
  package gave the interface of the module the target of the library by its
  name in the build tree, which an installed package does not have

- `map_back_solution()` and `map_forward_solution()` read the potentials of
  a copy without its flow conservation Constraint out of an empty vector,
  and crashed: they now throw, as documented; `map_forward_solution()` also
  mapped the flows under the condition of the potentials, i.e., only when the
  Constraint were there, never when `solc` asked for the flows alone and
  also when it asked for the potentials alone

- `get_R3_Block()` gave a copy with the closed arcs of the original open,
  since a closed arc is a fixed Variable and the copy was loaded from the
  capacities and costs alone; e.g., a `LagrangianDualSolver` with its
  sub-Block copied, registered after some arcs were closed, solved the
  problem as it was before

- `dual_feasible( ceps , true )` took every non-row Stuff active on a flow
  Variable for a `BoxConstraint`, while the Objective is one of them and the
  bound constraints are `LB0Constraint`, and crashed on every instance

## [0.8.0] - 2026-11-03

### Added

- the tester checks what each physical Modification says it changes
  (`changes()`) against what the change does to the model, written down in
  the tester, for every type of `MCFBlockMod`

- the makefiles build the C++20 module `smspp.mcfblock` when `SMSppMOD` is
  not empty (e.g., `make SMSppMOD=1`), with clang++ 16 or later [see
  `lib/makefile-mod` of SMS++]

- the C++20 module `smspp.mcfblock` (`src/MCFBlock.cppm`), which exports
  every name that the headers declare at namespace scope and re-exports
  `smspp`, so that a source file can write `import smspp.mcfblock;` in place
  of the `#include` of the headers; it is built with the CMake option
  `SMSpp_BUILD_MODULE`, as the target `SMS++::MCFBlock_module`

### Changed

- the README leaves the channels that distribute SMS++ to the
  installation guide of the wiki (Installing-SMS++), keeping the names
  of the packages of the module

- the Modification of the module say what they change to the constructor
  of `Modification`, since `changes()` is no longer virtual and returns
  that value, which whoever forwards them can refine with `set_changes()`

- the pipeline builds the module also with its makefiles, after CMake, and
  runs on a change of the makefiles too [see `ci/makefile` of the umbrella]

- `SMSpp_BUILD_MODULE` no longer stops the configuration when the C++20
  module cannot be built, i.e., with a CMake older than 3.28, a generator
  other than Ninja or Visual Studio, a compiler other than Clang 16 (with
  `clang-scan-deps`) or MSVC 19.34, or a module it imports that is not
  there: the option is turned off with a warning that says why, and the
  build goes on with the headers [see `cmake/CheckModule.cmake` of SMS++]

- the instances of `data/` are downloaded and extracted by the targets
  `download_mcf_<fmt>` and `extract_mcf_<fmt>`, written as in every module
  that keeps its instances in the Package Registry, and the marker of the
  extraction carries the format in its name, so that a tree extracted
  before extracts once more; `download_dmx` and `extract_dmx` are now
  `download_mcf_dmx` and `extract_mcf_dmx`, which `run_dmx2nc4` builds
  first

### Removed

- the forms of `chg_costs()`, `chg_ucaps()` and `chg_dfcts()` taking an
  iterator, and their registration in the methods factory, which has only
  the span forms; `map_forward_Modification()`, `map_back_Modification()`
  and the tester pass a span

### Fixed

- on Windows, the executables that copy their DLLs next to themselves
  are linked one at a time (a job pool of Ninja), since two copies of the
  same DLL into one directory collided (e.g., with the clang++ of MSYS2)

- with the compilers of MinGW (MSYS2) the target asks whoever links it
  for the symbol that forces the module in, as with MSVC and on macOS:
  the linker imports a DLL only for the symbols asked for, so that a
  program that used none had the module left out and its classes
  missing from the factory

- the makefiles of the tests and of the tools build also with g++: they
  take the option that stops at the first error and the one of the
  debugging information, which clang++ and g++ spell differently
  (`-ferror-limit=1` and `-glldb` against `-fmax-errors=1` and `-ggdb`),
  from `SMSppSWERR` and `SMSppSWDBG` of `lib/makefile-OS` of SMS++

- the documentation of `MCFBlock.h`: the TeX quotes around a node and an
  arc opened a code span that Doxygen never closed, so that it dropped
  the class `MCFBlock` from the reference and took its methods for free
  functions

## [0.7.0] - 2026-10-09

### Added

- `MCFSolution::drop_physical_values()` drops the flows of the arcs that a
  `MCFBlockMod` of type `eRmvArc` removed, taking away the entries of the
  arcs removed at the end and zeroing the slots of those deleted in the
  middle

- a tester of the module, `test/`, that needs nothing but the core SMS++
  library: it builds its instances in memory and checks the DIMACS and
  netCDF round trips of instances with no arcs, with unbalanced deficits,
  with infinite capacities, with closed and with deleted arcs; every change
  of the data, in its single, Range and Subset forms, empty ones included,
  against the abstract representation and against the Modification a
  `FakeSolver` receives, under `eNoMod`, `eModBlck` and `eDryRun` too, and
  the other way round; the value and the feasibility of a flow set by hand,
  the valid bounds, and a sequence of random changes drawn with a fixed
  seed. It carries the label of the module, and the pipeline of the module
  builds the module alone and runs it

- `is_direction()`, `is_direction( bool )` and `has_directions()`: a MCFBlock
  knows what a direction of its own is, i.e., a flow that conserves at every
  node with all the deficits zero, that is nonnegative on the arcs of
  infinite capacity and that is zero on all the others, an arc of finite
  capacity leaving no room to move for ever. `is_sol_feasible()` takes from
  the `MCFSolution` whether what it holds is a solution or a direction, that
  method not going through the Variable, and checks it accordingly

### Changed

- the data archive is downloaded by version: `DATA_VERSION` in CMakeLists.txt
  names the version of the Package Registry to read, and the archive and the
  marker of its extraction carry it in their name, so that a tree holding
  an older extraction (the cache of the CI, or a clone extracted before)
  downloads and extracts again instead of running on the old data;
  data/upload-dmx publishes the archive under that version

- whoever links the module keeps it: the classes of a module register
  themselves in the factory from a static initialiser, and a linker that
  drops what looks unused takes the registration away with it, so the target
  now tells whoever links it to keep the symbol that forces the module in,
  and on ELF, where naming the symbol is not enough, the library as a whole

- `chg_costs()`, `chg_ucaps()` and `chg_dfcts()` take their data as a
  `std::span< const double >`, whose length they check against the Range or
  the Subset instead of reading past the end, and are registered in the
  methods factory in that form too; the forms taking an iterator stay, and
  defer to the span ones

### Fixed

- a flow ColVariable fixed at a value other than 0 makes the MCFBlock
  throw, as documented, instead of closing the arc as if it were fixed at 0

- `serialize()` did not record the closed arcs, which came back open with
  the capacity they had before being closed, i.e., the feasible set changed:
  a closed arc is now written with capacity 0 and its cost, as `print( 'C' )`
  does for the DIMACS format, "U" being written also when all the
  capacities are otherwise infinite. After a round trip the arc is open with
  capacity 0, the feasible set being the same, while the capacity it had
  before being closed is not in the file

- `generate_abstract_constraints()` on a MCFBlock with no capacities read
  the right-hand sides of the bound Constraint out of the empty vector
  rather than setting them to +Inf

- `load( std::istream )` refused the capacity "+Inf" that `print( 'C' )`
  writes for an arc of infinite capacity, so that a DIMACS file written by
  the MCFBlock could not be read back

- the arcs deleted before the flow conservation Constraint were generated
  were left out of them, while an arc deleted afterwards keeps its (fixed)
  flow Variable there: `add_arc()` in the slot of such an arc, and
  `remove_arc()` of the last arc when such an arc came right before it,
  threw looking for the Variable there. `deserialize()` now also fixes to 0
  the flow Variable of the deleted arcs, as `remove_arc()` does

- `remove_arc()` of the last arc on a MCFBlock with no static arcs, all the
  other arcs being deleted, read the cost of the arc before the first one

- `chg_costs()` and `chg_ucaps()` on a Range ending on deleted arcs compared
  the new values of the arcs before them with the wrong entries, and could
  leave some of them unchanged

- `chg_dfcts()` on an unordered Subset of a MCFBlock with dynamic nodes told
  the static nodes from the dynamic ones by the number of static arcs,
  writing past the end of the static flow conservation Constraint

- `get_x()` on a Range starting after the first dynamic arc read the flows
  from the first dynamic arc on

- `get_valid_upper_bound( true )` returned -Inf until
  `get_valid_lower_bound()` had been called, and then never saw a change;
  after a `load()` from memory both bounds were -Inf; the bounds read the
  capacities out of the empty vector when all of them are infinite, and
  became NaN with a deleted arc: they now sum over the arcs there are

- `bound_feasible()`, `dual_feasible()`, `complementary_slackness()` and
  the DIMACS `print()` took quadratic time in the number of dynamic arcs,
  asking `is_closed()` of each arc, which walks the list of the dynamic flow
  Variable from one of its ends: they now read which arcs are closed in one
  pass [see `closed_arcs()`], and on a GOTO instance of 1024 nodes and 65536
  arcs the check of a solution goes from about 700 to about 5 million
  instructions

- on macOS a program linking the module lost the classes the module
  registers in the factories when the linker dropped the library, as it
  does under `-dead_strip_dylibs`, which conda sets: the target now asks the
  linker for the symbol that forces the module in (`-u`), which ld64,
  unlike the ELF linker, counts as a use of the library

- the step that fetches the data archive of this module says what went wrong
  when it goes wrong: the download is checked, an archive that did not arrive
  is removed instead of being left on disk for the build to take for the real
  one, and the message names the URL. A server that answers with an error page
  used to leave a file of a few bytes there, which made the next build fail
  while extracting it, with the message of `tar` and no mention of the
  download

- `load()` given no capacities or no deficits, which it documents as all
  capacities infinite and all deficits zero, read past the end of the empty
  vector

- `chg_ucap()` on a MCFBlock with no capacities returned without doing
  anything when the new capacity was finite, i.e., exactly when there was
  something to change, and `chg_dfct()` on one with no deficits sized them
  on the current number of nodes rather than on the maximum one

- `map_forward_Modification()` passed a change of the deficits on to the
  other `MCFBlock` as a change of its capacities, and, when this `MCFBlock`
  had no capacities or no deficits, read them out of the empty vector rather
  than passing on the infinite capacities and the zero deficits it has

- `map_forward_solution()` looked at the static bound Constraint where it
  had to look at the dynamic ones, setting to zero the duals of the dynamic
  bounds of the other `MCFBlock` whenever this one had no static bounds

## [0.6.1] - 2026-09-13

### Changed

- `is_sol_feasible()` and `is_sol_optimal()` say that they leave the
  Variable alone

## [0.6.0] - 2026-09-12

### Added

- accessors and setters to the flows and the potentials of `MCFSolution`, so
  that a Solver can fill it directly out of its own data structures rather
  than by writing the solution in the Variable and the Constraint of the
  `MCFBlock` and having it read back from there

- `is_sol_feasible()` and `is_sol_optimal()`, which check a Solution, i.e., a
  flow and potentials taken from the outside

### Changed

- the version of the module is the git tag of its repository, or the
  VERSION.txt of a release tarball, and the shared library carries it: its
  SONAME is major.minor while the major is 0, and it is installed with an
  RPATH relative to itself, so that an installed tree keeps working wherever
  it is moved

### Removed

- the MCFClass submodule, which is in MCFClassSolver

## [0.5.1] - 2025-12-12

### Fixed

- the order in which some conditions are checked

- avoid static vectors prone to static initialization fiasco

## [0.5.0] - 2024-02-28

### Changed

- adapted to new CMake / makefile organisation

- MCFClass is now a submodule of MCBlock rather than having to be a
  submodule of the umbrella (i.e., it is now found in ./MCFClass
  rather than in ../MCFClass)

## [0.4.4] - 2023-05-23

### Changed

- now using general RowConstraint::is_feasible()

## [0.4.3] - 2022-08-25

### Fixed

- include header <iomanip>

## [0.4.2] - 2022-06-28

Mainly a fix release after much improved testing

### Added

- added support for RelaxIV

- added un\_ModBlock and get\_objective_value()

- added MCFBlock::set\_*( Subset )

### Changed

- completely reworked arc deletion in the middle: the arc
  is no longer immediately removed from the existing flow
  conservation constraints; this only happens (if necessary)
  when a new arc is added in its place. this required several
  changes in the logic (arc being deleted in now
  C[ arc ] == NaN) that brought several changes, hopefully
  leading to less work by not changing stuff related to deleted
  arcs (which is useless)

- improved tester

- completely reworked selection of :MCFClass in MCFSolver

- adapted to new channel management

- adapted to new load/print interface

- reworked signature of get\_* and set\_* methods in MCFBlock

### Fixed

- fixed another stoopid bug in MCFBlock::open_arcs( Range )

- caught a logic error: a user may try to un-fix a variable
  corresponding to a deleted arc, which would succeed in the
  abstract representation but not in the physical one: this is
  now found out and exception is thrown

- fixed issues about open/close-ing deleted arcs: both in
  MCFBlock and MCFSolver, since an arc that is currently not
  deleted in MCFBlock can still be "seen" as deleted in a
  MCFSolver if the Modification re-adding it has not been
  processed yet

- fixed blunder in new logic for open/close_arc( Range )

- fixed minor (but significant) bug

- fixed stupid bug in set\_*( range )

- corrected blunder in map\_forward\_Modification

- added proper lock() and unlock() in MCFSolver

- fixed flaw in MCFSolution

## [0.4.1] - 2021-12-07

Minor point release to avoid the master branch to become too stale:

### Changed

- changed useabstract to hint from order

### Fixed

- fixed flaw in flow_feasible()

- fixed an issue in MCFSolution + minor changes

## [0.4.0] - 2021-02-05

### Added

- Managed vectors in Configurations.

- Added some preprocess.

### Fixed

- Using proper eps in var.is_feasible.

## [0.3.1] - 2020-09-24

### Fixed

- Workaround for default MCFSolver setting.

## [0.3.0] - 2020-09-16

### Added

- Support for MCFCplex class.

- Support for new configuration framework.

## [0.2.0] - 2020-03-06

### Fixed

- Just updated to release version.

## [0.1.2] - 2020-03-04

### Fixed

- Minor fixes in namespace use.

## [0.1.1] - 2020-02-10

### Fixed

- Minor fix in makefile support.

## [0.1.0] - 2020-02-07

### Added

- First test release.

[Unreleased]: https://gitlab.com/smspp/mcfblock/-/compare/0.9.0...develop
[0.9.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.8.0...0.9.0
[0.8.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.7.0...0.8.0
[0.7.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.6.1...0.7.0
[0.6.1]: https://gitlab.com/smspp/mcfblock/-/compare/0.6.0...0.6.1
[0.6.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.5.1...0.6.0
[0.5.1]: https://gitlab.com/smspp/mcfblock/-/compare/0.5.0...0.5.1
[0.5.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.4.4...0.5.0
[0.4.4]: https://gitlab.com/smspp/mcfblock/-/compare/0.4.3...0.4.4
[0.4.3]: https://gitlab.com/smspp/mcfblock/-/compare/0.4.2...0.4.3
[0.4.2]: https://gitlab.com/smspp/mcfblock/-/compare/0.4.1...0.4.2
[0.4.1]: https://gitlab.com/smspp/mcfblock/-/compare/0.4.0...0.4.1
[0.4.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.3.1...0.4.0
[0.3.1]: https://gitlab.com/smspp/mcfblock/-/compare/0.3.0...0.3.1
[0.3.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.2.0...0.3.0
[0.2.0]: https://gitlab.com/smspp/mcfblock/-/compare/0.1.2...0.2.0
[0.1.2]: https://gitlab.com/smspp/mcfblock/-/compare/0.1.1...0.1.2
[0.1.1]: https://gitlab.com/smspp/mcfblock/-/compare/0.1.0...0.1.1
[0.1.0]: https://gitlab.com/smspp/mcfblock/-/tags/0.1.0
