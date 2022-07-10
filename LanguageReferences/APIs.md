# APIs

```ts
export as namespace HXS;

import { ASTNode, ASTNodeTemplate } from '3h-ast';

export declare const HELP_SYMBOL: unique symbol;
export declare const CONSTRUCTOR_SYMBOL: unique symbol;
export declare const BASE_SYMBOL: unique symbol;
export declare const PROMISE_SYMBOL: unique symbol;

export declare type ContextValue =
    | null
    | boolean
    | number
    | string
    | Dict
    | FunctionHandler
    | ContextValue[];

export interface Dict {
    [key: string]: ContextValue;
    [HELP_SYMBOL]?: string;
    [CONSTRUCTOR_SYMBOL]?: ContextValue;
    [BASE_SYMBOL]?: ContextValue;
    [PROMISE_SYMBOL]?: Promise<ContextValue>;
}

export declare type ValueNode = ASTNodeTemplate<'value', {
    value: ContextValue;
}>;

export declare type SyntaxNode = ASTNode | ValueNode;

/**
 * absolutePath -> exports
 */
export declare type ResolvedModules = Record<string, Dict>;

export interface ScriptContext {
    store: Dict;
    exports: Dict;
    resolvedModules: ResolvedModules;
    source: string;
    basePath: string;
    /**
     * [old, ..., new]
     */
    stack: string[];
}

export declare type SyntaxHandler = (buffer: SyntaxNode[], index: number, context: ScriptContext) => void;

export interface FunctionHandler<T extends ContextValue = ContextValue> {
    (rawArgs: readonly SyntaxNode[], referrer: SyntaxNode, context: ScriptContext): T;
    [HELP_SYMBOL]?: string;
}

export declare namespace Utils {

    /**
     * A stable in-place sorting function.
     */
    const sort: <T>(array: T[], compare: (a: T, b: T) => number) => void;

    /**
     * Remove specific element(s) from the array.
     * (Default count: `array.length - start`)
     */
    const removeElements: (array: any[], start: number, count?: number) => void;

    const normalizeIndex: (index: number, arraySize: number, referrer: SyntaxNode, context: ScriptContext, allowEnd?: boolean) => number;

    /**
     * Throw a specific error with environment info appended.
     */
    const raise: (constructor: ErrorConstructor, message: string, referrer: SyntaxNode | null, context: ScriptContext | null) => never;

    const parseNumber: (node: NumberNode, context: ScriptContext) => number;

    const isDict: (value: unknown) => value is Dict;

    const createDict: (dict: Dict) => Dict;

    const createValueNode: (value: ContextValue, referrer: SyntaxNode) => ValueNode;

    const createRawArray: (array: ContextValue[], referrer: SyntaxNode) => SyntaxNode[];

    const replaceBuffer: (buffer: SyntaxNode[], start: number, width: number, replacement: SyntaxNode) => void;

    /**
     * Excute the callback with the temporary variables
     * defined in context store and recover conflicting
     * variables after execution.
     */
    const injectTemp: (store: Dict, variables: Dict, callback: () => void) => void;

    const extendContext: (context: ScriptContext, store: Dict) => ScriptContext;

    const injectHelp: <T>(helpInfo: string, target: T) => T;

    const toString: (value: ContextValue, previewSize?: number, previewIndent?: string) => string;

    const toDisplay: (value: ContextValue, previewSize?: number | undefined, previewIndent?: string | undefined) => string;

    const filterValue: (value: unknown) => ContextValue;

}

export declare const isInvocable: (target: ContextValue) => boolean;

export declare const invoke: (target: ContextValue, rawArgs: readonly SyntaxNode[], referrer: SyntaxNode, context: ScriptContext, thisArg: ContextValue) => ContextValue;

export interface ArgDefinition {
    name: string;
    required: boolean;
    rest: boolean;
    default: ContextValue;
}

export interface ArgList {
    args: ArgDefinition[];
    requiredCount: number;
    restArg: string | null;
}

/**
 * Parse single argument declaration.
 */
export declare const parseArg: (rawArgList: readonly SyntaxNode[], begin: number, end: number, context: ScriptContext) => ArgDefinition;

/**
 * Parse argument list.
 */
export declare const parseArgList: (rawArgList: readonly SyntaxNode[], context: ScriptContext) => ArgList;

export declare type FunctionCallback = (args: ContextValue[], referrer: SyntaxNode, context: ScriptContext) => ContextValue;

export declare const createFunctionHandler: (minArgCount: number, maxArgCount: number, callback: FunctionCallback) => FunctionHandler;

/**
 * Create an expression from source code.
 */
export declare const createInlineExpression: (buffer: readonly SyntaxNode[], index: number, context: ScriptContext) => FunctionHandler;

export declare const inlineExpressionHandler: SyntaxHandler;

/**
 * Create an expression from source code.
 */
export declare const createInlineExpression: (buffer: readonly SyntaxNode[], index: number, context: ScriptContext) => FunctionHandler;

export declare const inlineExpressionHandler: SyntaxHandler;

export interface OperatorDefinition {
    symbol: string;
    priority: number;
    ltr: boolean;
    handler: SyntaxHandler;
}

export declare const getOperatorSymbol: (node: OperatorNode) => string;

/**
 * List of operator definitions.
 */
export declare const operators: readonly OperatorDefinition[];

/**
 * A utility map. (operator->handler)
 */
export declare const operatorHandlers: ReadonlyMap<string, SyntaxHandler>;

/**
 * Another utility map. (operator->priority)
 */
export declare const operatorPriorities: ReadonlyMap<string, number>;

export declare const evalBinaryOperation: <T extends ContextValue, U extends ContextValue>(a: ContextValue, b: ContextValue, magicName: string | null, typeA: string | null, typeB: string | null, defaultHandler: (a: T, b: U) => ContextValue, buffer: SyntaxNode[], index: number, context: ScriptContext) => ContextValue;

export declare const evalUnaryOperation: <T extends ContextValue>(value: ContextValue, magicName: string | null, type: string | null, defaultHandler: (value: T) => ContextValue, buffer: SyntaxNode[], index: number, context: ScriptContext) => ContextValue;

export declare const createBinaryOperator: <T extends ContextValue, U extends ContextValue>(magicName: string | null, typeA: string | null, typeB: string | null, defaultHandler: (a: T, b: U) => ContextValue) => SyntaxHandler;

export declare const createUnaryOperator: <T extends ContextValue>(magicName: string | null, type: string | null, defaultHandler: (value: T) => ContextValue) => SyntaxHandler;

export declare const createAdditionalAssignmentOperator: <T extends ContextValue, U extends ContextValue>(magicName: string | null, typeA: string | null, typeB: string | null, defaultHandler: (a: T, b: U) => ContextValue) => SyntaxHandler;

export declare const getKeysOf: (dict: Dict, referrer: SyntaxNode, context: ScriptContext) => ContextValue[];

export declare const hasProperty: (dict: Dict, key: ContextValue, keyReferrer: SyntaxNode, operationReferrer: SyntaxNode, context: ScriptContext) => ContextValue;

export declare const removeProperty: (target: ContextValue, key: ContextValue, keyReferrer: SyntaxNode, operationReferrer: SyntaxNode, context: ScriptContext) => void;

export declare const getProperty: (target: ContextValue, key: ContextValue, allowMagic: boolean, keyReferrer: SyntaxNode, operationReferrer: SyntaxNode, context: ScriptContext) => ContextValue;

export declare const setProperty: (target: ContextValue, key: ContextValue, value: ContextValue, allowMagic: boolean, keyReferrer: SyntaxNode, operationReferrer: SyntaxNode, context: ScriptContext) => void;

export declare const createClass: (description: Dict, referrer: SyntaxNode | null, context: ScriptContext | null) => Dict;

export declare const getConstructorOf: (dict: Dict) => ContextValue;

export declare const isInstanceOf: (constructor: ContextValue, dict: Dict) => boolean;

export declare const builtins: Dict;

/**
 * Evalute a single node.
 */
export declare const evalNode: (node: SyntaxNode, context: ScriptContext) => ContextValue;

/**
 * Execute and replace the given node of the buffer.
 */
export declare const evalBufferNode: (buffer: SyntaxNode[], index: number, referrer: SyntaxNode, context: ScriptContext) => ContextValue;

export declare type OperatorNode = SymbolNode | SpanNode;

export declare type CompiledExpression = Readonly<{
    buffer: SyntaxNode[];
    operatorNodes: OperatorNode[];
}>;

export declare const compileExpression: (buffer: SyntaxNode[], context: ScriptContext) => CompiledExpression;

export declare const evalCompiledExpression: (compiledExpression: CompiledExpression, context: ScriptContext, copyBuffers: boolean, optimizeOperators: boolean) => ContextValue;

/**
 * Evalute an expression.
 */
export declare const evalExpression: (nodes: readonly SyntaxNode[], context: ScriptContext, begin?: number, end?: number) => ContextValue;

export declare type CompiledNodes = Readonly<{
    buffers: readonly (SyntaxNode[])[];
    operatorNodes: readonly (readonly OperatorNode[])[];
    endsWithSemicolon: boolean;
}>;

export declare const compileNodes: (nodes: readonly SyntaxNode[], context: ScriptContext, begin?: number, end?: number) => CompiledNodes;

export declare const evalCompiledNodes: (compiledNodes: CompiledNodes, context: ScriptContext, copyBuffers: boolean, optimizeOperators: boolean) => ContextValue;

/**
 * Evaluate the given nodes.
 */
export declare const evalNodes: (nodes: readonly SyntaxNode[], context: ScriptContext, begin?: number, end?: number) => ContextValue;

/**
 * Evalute an list.
 */
export declare const evalList: (nodes: readonly SyntaxNode[], context: ScriptContext, begin?: number, end?: number) => ContextValue[];

/**
 * Execute the given code.
 */
export declare const evalCode: (code: string, context?: Partial<ScriptContext> | undefined) => ContextValue;

```
