<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=FlipRing-File-Converter-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# FlipRing · Level 4 — Advanced

## Trace preview, saving and cancellation

| Boundary | What to inspect |
| --- | --- |
| Input path | File selection in the app populates the work list. Explorer Shift-drag uses the radial workflow. Test these entry points separately. |
| Preview and final conversion | Preview uses the same engine on a temporary copy of one input file up to 128 MiB. The displayed output size is measured from the temporary result. For a folder result, it sums the generated file sizes. A changed source invalidates the preview. Final conversion is a separate save action. |
| Cancellation and cleanup | After 60 seconds the app requests cancellation. Keep resources owned until the running worker finishes. Closing the preview can then remove the temporary result. |
| Failure handling | Confirm that the recovery action follows the reported cause. A source file named like FFmpeg should not be treated as a missing tool. A Python DLL conflict calls for a configuration check. |

## Keep the theme path separate

Since 1.14.0, a bundled Rust program generates Qt style rules during startup or theme changes. The theme path is separate from the conversion engine. See [1.14.0 implementation notes](../../../docs/versions/1.14.0.md#user-content-reading-level-4) and the [1.15.0 full source comparison](../../../docs/revision-audit/1.15.0.md) when diagnosing changes in behavior.

## Read earlier versions

| Version | What changed |
| --- | --- |
| [1.2.0](../versions/1.2.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.2.0.md#user-content-reading-level-4) | DragWheel Mono source. |
| [1.4.0](../versions/1.4.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.4.0.md#user-content-reading-level-4) | File conversion before the Studio redesign. |
| [1.6.0](../versions/1.6.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.6.0-reading.md#user-content-reading-level-4) | Shared file dialogs and motion. |
| [1.7.0](../versions/1.7.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.7.0.md#user-content-reading-level-4) | Saved presets and preflight checks. |
| [1.8.0](../versions/1.8.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.8.0-reading.md#user-content-reading-level-4) | Fixed window size and finite feedback. |
| [1.9.0](../versions/1.9.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.9.0.md#user-content-reading-level-4) | Workspace, recipes and review tools. |
| [1.10.0](../versions/1.10.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.10.0.md#user-content-reading-level-4) | Document engine development record. |
| [1.11.0](../versions/1.11.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.11.0.md#user-content-reading-level-4) | Basic conversion and document-engine checks. |
| [1.12.0](../versions/1.12.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.12.0.md#user-content-reading-level-4) | Saved quick actions, batch conversion that keeps folder structure, and light, dark or system themes. |
| [1.12.1](../versions/1.12.1.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.12.1.md#user-content-reading-level-4) | ABW and DIF input, embedded picture fixes and preset spacing. |
| [1.13.0](../versions/1.13.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.13.0.md#user-content-reading-level-4) | Before/after comparison, compatibility guidance, and more recovery options. |
| [1.14.0](../versions/1.14.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.14.0.md#user-content-reading-level-4) | Spacing and control states, with a Rust-generated Qt style. |
| [1.15.0, same level](../versions/1.15.0.md#user-content-reading-level-4) · [한국어](../../../docs/versions/1.15.0.md#user-content-reading-level-4) | Simpler navigation and real conversion previews. |

[English project guide and earlier versions](../../README.md) · [한국어](../../../docs/읽기안내/레벨4.md)
