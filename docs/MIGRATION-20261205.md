# ReSkate 20261205 compatibility

This release contains the TV DLL from the tested JishsVirtualTV-ReSkate20261205-Test.zip.
The user confirmed successful live testing on 10 December 2026. All 31 standalone
CTest tests passed in the recorded test run. Two-client synchronization has no
separate confirmation for this release.

The matching source is the tv-20261205-audit/repository build tree. The DLL SHA-256 is
`7dae2ed80102e5c6434835d1f4fdee1cfbffd0cd64eaad5dcff84ba5b03e03f3`.
The official ReSkate runtime SHA-256 is
`2d2cb32fcfc237d989aa8002b130a59d0afa17c5f12505fc3a27f885ccd55b7d`.

The audit checked the recursive render mutex at State offset zero and traced its
lock/unlock calls from status and rendering. Host field layouts were checked
against compiled release headers. Function prefixes, singleton and global
references were checked against the runtime DLL. Native game contracts were
checked against the game executable and release headers.

Menu visibility now uses ReSkate's publication setter. The host bridge, pinned
runtime contract and active vendored headers are updated together. See
AUDIT-20261205.json for the recorded RVAs, offsets and references, and
CTEST-20261205.txt for test results.

The existing DX12 camera-motion drift limitation remains.
