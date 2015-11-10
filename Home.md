# Getting started with Gruntjs
## Gruntjs will be self-contained inside project only

### Ensure that your npm is up-to-date

`npm update npm`

### Prepare package.json in your project home directory

`npm init`

basic minimalist package.json

	{
	  "name": "attendance-system",
	  "version": "1.0.0",
	  "description": "attendance system application",
	  "repository": {
	    "type": "git",
	    "url": "git+https://github.com/camelcasetechsd/attendance-system.git"
	  },
	  "license": "ISC",
	  "bugs": {
	    "url": "https://github.com/camelcasetechsd/attendance-system/issues"
	  },
	  "homepage": "https://github.com/camelcasetechsd/attendance-system#readme"
	}

###  Installing the CLI locally

`npm install grunt-cli`

###  Installing grunt base locally

`npm install grunt --save-dev` while developing only, run this command

###  Installing grunt plugins locally
you can find plugins at <https://github.com/gruntjs>

`npm install grunt-contrib-concat --save-dev` while developing only, run this command

_--save-dev update package.json with the required dependencies_

`npm install` in production, you are expected to run this command

`npm install` will read all deps in package.json and install them ,so in production development-only commands are replaced by that one command

## Prepare Gruntfile.js in your project home directory
grunt file Gruntfile.js would look like as follows to carry out the required functionality "concat all css and js files used, then minify both produce js and css files" ;

	// grunt wrapper function for all grunt-related tasks
	module.exports = function (grunt) {

	    // grunt tasks configuration
	    grunt.initConfig({
		// import all data in package.json inside pkg object in order to be able to access any data stored inside the json file
		pkg: grunt.file.readJSON('package.json'),
		// define object with some data that will be repeated, that way code would be much more simple
		// any object property can be read through format : <%= pkg.name %>
		dirs: {
		    jsSrc: 'public/js',
		    cssSrc: 'public/css',
		    bowerSrc: 'public/bower_components',
		    dest: 'public/concat'
		},
		// define an object per each task required to be run
		// following concat task configuration
		// concat task is expected to collect all js and css files into ones
		concat: {
		    // global options for both js and css
		    options: {
		        // separator between concatenated files
		        separator: '\n',
		        // process run on each file
		        // src is file content itself
		        // filepath is the path for the file to be concatenated
		        // original file path is printed above each file content, to help in debugging
		        process: function (src, filepath) {
		            return '/* OriginalFileName : ' + filepath + ' */ \n\n' + src;
		        }
		    },
		    // .js files configuration
		    js: {
		        // use ";" as a separator between JavaScript files to avoid corrupted code
		        options: {
		            separator: ';\n',
		        },
		        // produce a warning if any source file is not existing
		        nonull: true,
		        // destination JavaScript file which will hold concatenated content for all .js files
		        dest: '<%= dirs.dest %>/app.js',
		        // array of .js files expected to be concatenated
		        src: [
		            '<%= dirs.bowerSrc %>/jquery/dist/jquery.js',
		            '<%= dirs.bowerSrc %>/bootstrap/dist/js/bootstrap.js'
		        ]

		    },
		    // .css files configuration
		    css: {
		        // produce a warning if any source file is not existing
		        nonull: true,
		        // destination style sheet file which will hold concatenated content for all .css files
		        dest: '<%= dirs.dest %>/app.css',
		        // array of .css files expected to be concatenated
		        src: [
		            '<%= dirs.bowerSrc %>/font-awesome/css/font-awesome.css',
		            '<%= dirs.cssSrc %>/template-styling.css'
		        ]
		    }
		},
		// uglify task is expected to minify js file
		uglify: {
		    // uglify options
		    options: {
		        // banner is printed at the beginning of the output file ,check also footer
		        // here we print package name and today's date before the actual code
		        banner: '/*! <%= pkg.name %> <%= grunt.template.today("yyyy-mm-dd") %> */\n',
		        compress: {
		            // remove debugging code
		            // global definitions presumably hold a definition called "DEBUG",
		            // so any code under a conditional like this "if(DEBUG)" would not be allowed
		            global_defs: {
		                "DEBUG": false
		            },
		            // commented code is not allowed
		            dead_code: true,
		            // remove any operations related to console object
		            // for example, console logging is not allowed
		            drop_console: true
		        },
		        // erase all comments
		        preserveComments: false
		    },
		    // destination and source files
		    dist: {
		        files: {
		            '<%= dirs.dest %>/app.min.js': ['<%= dirs.dest %>/app.js']
		        }
		    }
		},
		// cssmin task is expected to minify css file
		cssmin: {
		    // destination and source files
		    dist: {
		        files: {
		            '<%= dirs.dest %>/app.min.css': ['<%= dirs.dest %>/app.css']
		        }
		    }
		}
	    });

	    // Load the plugin that provides the required tasks.
	    grunt.loadNpmTasks('grunt-contrib-concat');
	    grunt.loadNpmTasks('grunt-contrib-uglify');
	    grunt.loadNpmTasks('grunt-contrib-cssmin');

	    // Default task(s).
	    // it will run by calling grunt with no arguments passed
	    // here default task includes : concat, uglify and cssmin
	    grunt.registerTask('default', ['concat', 'uglify', 'cssmin']);

	};

### Run Grunt tasks using local grunt-cli

`./node_modules/.bin/grunt`

----

## References : 
* <http://gruntjs.com/getting-started>
* <https://github.com/gruntjs/grunt-contrib-concat>
* <https://github.com/gruntjs/grunt-contrib-cssmin>
* <https://github.com/gruntjs/grunt-contrib-uglify>
* <http://lisperator.net/uglifyjs/compress#global-defs>