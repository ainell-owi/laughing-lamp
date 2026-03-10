# Why a Pine Script Developer Might Publish Indicators in Both v5 and v6 on the Same Day

## Short Answer

Yes, there are several legitimate and practical reasons a skilled Pine Script developer would publish one indicator in version 5 and another in version 6 on the same release day. It does not necessarily indicate inconsistency or lack of expertise -- it is actually a common and rational practice during a language transition period.

## Key Reasons

### 1. Audience and Compatibility

Pine Script v6 was introduced by TradingView as the latest iteration, but a huge portion of the user base still runs scripts on v5. A developer publishing in v5 ensures maximum reach for indicators where backward compatibility matters, while using v6 for scripts that benefit from newer language features.

- **v5 indicator**: targets the broadest possible audience, including users on older TradingView plans or those who have not migrated their workflows.
- **v6 indicator**: leverages new syntax, types, or built-in functions only available in the latest version.

### 2. Feature Availability

Pine Script v6 introduced new capabilities (improved type system, methods, objects, enhanced map/array support, etc.) that may be essential for one indicator but unnecessary for another. If a simpler indicator works perfectly in v5 with no need for v6 features, there is no reason to force a migration.

- A complex indicator using v6-only features (e.g., user-defined types, method syntax) must be published in v6.
- A straightforward overlay or oscillator that only uses basic built-ins works fine in v5 and gains nothing from upgrading.

### 3. Dependency on Existing Libraries or Code

Pine Script allows importing libraries. If an indicator depends on a library that has only been published in v5, the developer may keep that indicator in v5 rather than rewrite or fork the library for v6. Meanwhile, a new standalone indicator can be built fresh in v6.

### 4. Incremental Migration Strategy

Professional developers often migrate their codebase incrementally rather than all at once. On any given day, some scripts in their pipeline may already be ported to v6 while others are still in v5. Publishing both on the same day simply reflects where each script is in the migration process.

### 5. Testing and Stability

A developer might trust a well-tested v5 indicator that has been stable for months and see no benefit in touching it. Meanwhile, a brand-new indicator built from scratch naturally starts in the latest version. "If it ain't broke, don't fix it" is a valid engineering principle.

### 6. TradingView Platform Constraints

TradingView's script publishing system does not require all scripts from one author to use the same Pine Script version. Each script is independently versioned. There is no platform-level incentive to unify versions across all published indicators.

## When It Might Be a Concern

The only scenario where mixed versions could signal a problem is if the developer is copying or reselling others' work without understanding the underlying code. In that case, version mismatches might be accidental rather than intentional. But for a recognized, leading developer, mixed versions are almost always a deliberate choice.

## Summary

| Reason | v5 Indicator | v6 Indicator |
|--------|-------------|-------------|
| Audience reach | Broader compatibility | Smaller but growing audience |
| Feature needs | Basic built-ins suffice | Needs v6-only features |
| Library dependencies | Depends on v5 library | No legacy dependencies |
| Migration status | Not yet ported | Built fresh in v6 |
| Stability | Battle-tested, no reason to change | New development |

Publishing in both versions on the same day is normal, practical, and expected during any language version transition period.
