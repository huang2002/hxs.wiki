# APIs

```ts
export as namespace HXS;

import { ASTNode, ASTNodeTemplate } from '3h-ast';

export declare type RulePatternElement =
    | { type?: void; }
    | { type: 'value'; }
    | { type: 'word'; }
    | { type: 'glob'; }
    | { type: 'number'; }
    | { type: 'symbol'; value: string; }
    | { type: 'span'; start: string; };

export declare type RulePattern = RulePatternElement[];

export declare type InternalValue = ASTNodeTemplate<'value', { value: EvalContextValue; }>;

export declare type ExpressionPart = ASTNode | InternalValue;

export interface RuleHandlerEnvironment {
    fileName: string;
    line: number;
    column: number;
}

export interface RuleHandler {
    (parts: readonly ExpressionPart[], context: EvalContext, env: RuleHandlerEnvironment): EvalContextValue | void;
    [Common.HELP_SYMBOL]?: string;
}

export interface Rule {
    pattern: RulePattern;
    handler: RuleHandler;
}

export declare namespace RuleUtils {

    /**
     * Tells whether the given parts match
     * the beginning of specific pattern.
     */
    const match: (pattern: RulePattern, parts: ExpressionPart[]) => boolean;

    const ANY: RulePatternElement;

    const VALUE: RulePatternElement;

    const WORD: RulePatternElement;

    const GLOB: RulePatternElement;

    const NUMBER: RulePatternElement;

    const BACKQUOTE: RulePatternElement;
    const TILDE: RulePatternElement;
    const EXCLAMATION: RulePatternElement;
    const AT: RulePatternElement;
    const HASH: RulePatternElement;
    const DOLLAR: RulePatternElement;
    const PERCENT: RulePatternElement;
    const CARRET: RulePatternElement;
    const AND: RulePatternElement;
    const STAR: RulePatternElement;
    const UNDERSCORE: RulePatternElement;
    const MINUS: RulePatternElement;
    const PLUS: RulePatternElement;
    const EQUAL: RulePatternElement;
    const PIPE: RulePatternElement;
    const BACKSLASH: RulePatternElement;
    const COLON: RulePatternElement;
    const SEMICOLON: RulePatternElement;
    const DOUBLE_QUOTE: RulePatternElement;
    const QUOTE: RulePatternElement;
    const COMMA: RulePatternElement;
    const DOT: RulePatternElement;
    const SLASH: RulePatternElement;
    const QUESTION: RulePatternElement;

    const SPAN_PARATHESIS: RulePatternElement;
    const SPAN_BRACE: RulePatternElement;
    const SPAN_BRACKET: RulePatternElement;

}

export declare const rules: Rule[];

export declare type EvalContextValue =
    | null
    | boolean
    | number
    | string
    | { [key: string]: EvalContextValue; } // Dict
    | RuleHandler
    | EvalContextValue[];

export declare type Dict = Record<string, EvalContextValue>;

export declare type EvalContext = Map<string, EvalContextValue>;

export declare namespace Common {

    /**
     * Raise specific error with provided message.
     * (Environment information will be appended to the message.)
     */
    const raise: (
        constructor: ErrorConstructor,
        msg: string,
        env: RuleHandlerEnvironment,
    ) => never;

    /**
     * Check argument count and throw errors if needed.
     */
    const checkArgs: (
        args: unknown[],
        env: RuleHandlerEnvironment,
        functionName: string,
        minCount: number,
        maxCount: number,
    ) => void;

    const isDict: (v: unknown) => v is Record<string, unknown>;

    /**
     * Creates a standard dict. (null prototype)
     */
    const createDict: (dict: Dict) => Dict;

    /**
     * Converts the given value into a string
     * using similar rules used by built-in `string` function.
     * When `shallow` is set to `true`,
     * arrays become `'<array>'` instead of expanded version.
     */
    const toString: (value: unknown, shallow?: boolean) => string;

    /**
     * A symbol used to define help info on rule handlers
     */
    const HELP_SYMBOL: unique symbol;

    /**
     * Inject help info into the given handler
     */
    const injectHelp: (help: string, target: RuleHandler) => RuleHandler;

}

/**
 * Built-in libs.
 */
export declare const libs: Map<string, Record<string, EvalContextValue>>;

export declare const builtins: EvalContext;

export declare const evalAST: (
    ast: readonly ExpressionPart[],
    context: EvalContext,
    fileName: string,
) => EvalContextValue;

/**
 * Evaluate comma separated list.
 */
export declare const evalList: (
    list: readonly ExpressionPart[],
    context: EvalContext,
    fileName: string,
) => EvalContextValue[];

/**
 * Default context: `new Map(builtins)`
 * Default fileName: `'unknown'`
 */
export declare const evalCode: (
    code: string,
    context?: Map<string, EvalContextValue>,
    fileName?: string,
) => EvalContextValue;
```
