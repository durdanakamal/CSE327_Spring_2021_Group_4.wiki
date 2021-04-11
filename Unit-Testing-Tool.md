# Jest - Javascript Unit Testing Framework

## Overview

Jest is a Javascript Testing Framework. It can be implement on projects which use: Babel, TypeScript, Node, React, Angular, Vue and more. Jest helps to make tests which easily keeps track of large objects. The snapshots are embedded inline or live alongside the tests.
Performance is great in Jest because the test processes are parallel and individual. Jest first runs the tests which failed previously, and then reorganizes runs based on how long the test files take.

## Test Suite

A test suite is a collection of test cases which are meant to be used to test a software program to display its individual set of behaviour.
Jest is a JavaScript testing framework which focuses on simplicity & can be work on projects which use Bable, TypeScript, Node etc.
Jest has zero config on JavaScript projects.
The snapshots are live either alongside the tests or embedded inline.
The test process are parallelized and individual.

## Test Runner

A test runner is used to  coordinate  the execution of tests and give the result to the user.
Jest can be run directly from command line which also known as CLI and also other options are:
* Running from command line
* Yarn
* npm scripts
* Camelcase
* Dashed args.

## Additional Configuration

### Generate a basic configuration file
Jest asks a few questions and generates a basic configuration file using the command line:
     
    jest --init

### Using Babel
Install via **yarn**:

    yarn add --dev babel-jest @babel/core @babel/preset-env
Create **babel.config.js** file in the root of your project to configure according to the latest version of Node:

    // babel.config.js
    module.exports = {
    presets: [['@babel/preset-env', {targets: {node: 'current'}}]],
    };

**Objectives**:

1. To make your Babel config jest-aware
2. Babel 6 support

### Using webpack
To manage assets, styles, and compilation, you can use in your webpack project.

### Using parcel
To manage assets, styles, and compilation, you can use in your parcel-bundler project, and it does not require any configuration.

### Using Typescript
Jest supports TypeScript, via Babel.
Install the @babel/preset-typescript via yarn:

    yarn add --dev @babel/preset-typescript

Then add **@babel/preset-typescript** to the list of presets in your **babel.config.js**.

    // babel.config.js
    module.exports = {
      presets: [
        ['@babel/preset-env', {targets: {node: 'current'}}],
    +    '@babel/preset-typescript',
      ],
    };

## Testing This Method:

    import static org.junit.Assert.assertEquals;
    import org.junit.Test;
    public class TestAdder {
	 public void testSumPositiveNumberOneAndOne()
	 {
                     Adder adder = new AdderImpl();
                    assertEquals(2, adder.add(1, 1));
      }
	public void testSumPositiveNumbersOneAndTwo()
	 {
        Adder adder = new AdderImpl();
        assertEquals(3, adder.add(1, 2));
         }
	public void testSumPositiveNumbersTwoAndTwo()
	 {
        Adder adder = new AdderImpl();
        assertEquals(4, adder.add(2, 2));
         }
	public void testSumZeroNeutral()
	 {
        Adder adder = new AdderImpl();
        assertEquals(0, adder.add(0, 0));
	 }
	 
	public void testSumNegativeNumber()
	 {
        Adder adder = new AdderImpl();
        assertEquals(-5, adder.add(-3, -2));
     }
	public void testSumPositiveAndNegative()
	 
	 {
        Adder adder = new AdderImpl();
        assertEquals(0, adder.add(-1, 1));
     }
	public void testSumLargeNumbers()
	 
	 {
        Adder adder = new AdderImpl();
        assertEquals(3521, adder.add(3541, 978));
	 }
	}

## Test Class:

    interface Adder
    {
	int add(int x, int y)
	}
	class Addermpl implements Adder {
	public int add(int x,int y)
	{
        return x + y;
	}
	}
