All the code on this page is one [program](http://ms-playground.appspot.com/p/gE6FZ3dzxN), the documentation here is very extensive and should serve as a basic introduction to Go and the [unthermo](https://godoc.org/bitbucket.org/proteinspector/ms/unthermo) library.
For more information on the language, visit the [Go documentation](http://golang.org/doc/effective_go.html) pages.

The following program will print out the spectrum of one scan in a Thermo RAW File. Every line of the output is a peak registered by the mass spectrometer, characterized by an m/z value in Da and an intensity in the mass spectrometer's unit of abundance

Every Go program with a main function starts with _package main_.
The _ms_ and _unthermo_ library are imported to read a RAW file. _fmt_ and _log_ packages are for output to stdout and stderr. The _flag_ package is used to set a default RAW file on the playground, and give the user the chance to read out their own files with the -raw flag on command line.

	package main

	import (
		"bitbucket.org/proteinspector/ms"
		"bitbucket.org/proteinspector/ms/unthermo"
		"flag"
		"fmt"
		"log"
		
	)

Scan number and filename are set by command line flags.

	func main() {
		var scannumber int
		var filename string

		//Parse arguments
		flag.IntVar(&scannumber, "sn", 1, "the scan number")
		flag.StringVar(&filename, "raw", "small.RAW", "name of the RAW file")
		flag.Parse()

The RAW file is opened by the unthermo library, its handle is saved in variable file. If there is an error opening the file, the error is written to stderr. The defer statement defers closing the file to the end of the program.

		file, err := unthermo.Open(filename)
		if err != nil {
			log.Fatal(err)
		}
		defer file.Close()

An ms.Scan contains a spectrum, which is an array of peaks. For each peak, the m/z and intensity are printed, separated by space.

		printspectrum(file.Scan(scannumber))
	} //end main


	func printspectrum(scan ms.Scan) {
		for _, peak := range scan.Spectrum() {
			fmt.Println(peak.Mz, peak.I)
		}
	}