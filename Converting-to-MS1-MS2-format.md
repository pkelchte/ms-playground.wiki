Converting RAW files to an open format previously required a Windows installation. Using the unthermo library, we can now generate executables to do this conversion step on other platforms as well. One of the easiest open formats is the [MS1](http://fields.scripps.edu/sequest/unified/MS1Format.html)/[MS2](http://fields.scripps.edu/sequest/unified/MS2Format.html) format, which we therefore created a converter for.

Execute as: `converter --raw myfile.raw --ms1 myfile.ms1 --ms2 myfile.ms2`

Here, we chose to take the raw peaks for the ms1 spectra and the centroided peaks for the ms2 spectra. This makes sense in our pipeline, where we assign accurate precursor masses to the ms2 spectra using bullseye. However, one can easily adapt this to one's own needs.

If you have any questions about this project, please contact me at `matthew [dot] the [at] scilifelab [dot] se`

```go
/*
The converter tool outputs the spectra in ms1/ms2 format
Compile here: http://ms-playground.appspot.com/
Author: Matthew The (matthew [dot] the [at] scilifelab [dot] se)
*/
package main

import (
  "bitbucket.org/proteinspector/ms"
  "bitbucket.org/proteinspector/ms/unthermo"
  "flag"
  "fmt"
  "os"
  "time"
  "io"
)

func check(e error) {
  if e != nil {
    panic(e)
  }
}

func main() {
  var fileName string
  var ms1FileName string
  var ms2FileName string
  var overwrite bool
  flag.StringVar(&fileName, "raw", "small.RAW", "name of the subject RAW file")
  flag.StringVar(&ms1FileName, "ms1", "/tmp/small.ms1", "name of the ms1 output file")
  flag.StringVar(&ms2FileName, "ms2", "/tmp/small.ms2", "name of the ms2 output file")
  flag.BoolVar(&overwrite, "overwrite", false, "overwrite output files if they exist")
  flag.Parse()

  file, err := unthermo.Open(fileName)
  check(err)
  defer file.Close()
  
  var writeFlags int
  if overwrite {
    writeFlags = os.O_RDWR | os.O_CREATE
  } else {
    writeFlags = os.O_RDWR | os.O_CREATE | os.O_EXCL
  }
  
  ms1File, err := os.OpenFile(ms1FileName, writeFlags, 0666)
  check(err)
  defer ms1File.Close()
  
  ms2File, err := os.OpenFile(ms2FileName, writeFlags, 0666)
  check(err)
  defer ms2File.Close()
  
  t := time.Now()
  fmt.Fprintf(ms1File, "H\tCreationDate\t%s\n", t.Format(time.UnixDate))
  fmt.Fprintf(ms1File, "H\tExtractor\tMS Playground Converter\n")
  fmt.Fprintf(ms1File, "H\tExtractor version\t0.0\n")
  fmt.Fprintf(ms1File, "H\tSource file\t%s\n", fileName)
  
  fmt.Fprintf(ms2File, "H\tCreationDate\t%s\n", t.Format(time.UnixDate))
  fmt.Fprintf(ms2File, "H\tExtractor\tMS Playground Converter\n")
  fmt.Fprintf(ms2File, "H\tExtractor version\t0.0\n")
  fmt.Fprintf(ms2File, "H\tSource file\t%s\n", fileName)
  
  fmt.Printf("Found %d spectra\n", file.NScans())
  for i := 1; i <= file.NScans(); i++ {
    if i % 100 == 1 {
      fmt.Printf("Processing spectrum %d (%.2f%%)\n", i, float32(i*100)/float32(file.NScans()))
    }
    scan := file.Scan(i)
    if scan.MSLevel == 1 {
      writeSpectrum(ms1File, scan, i)
    } else if scan.MSLevel == 2 {
      writeSpectrum(ms2File, scan, i)
    }    
  }
}

func writeSpectrum(outputFile io.Writer, scan ms.Scan, i int) {
  if len(scan.PrecursorMzs) > 0 {
    fmt.Fprintf(outputFile, "S\t%d\t%d\t%.5f\n", i, i, scan.PrecursorMzs[0])
  } else {
    fmt.Fprintf(outputFile, "S\t%d\t%d\n", i, i)
  }
  centroided := (scan.MSLevel == 2)
  spectrum := scan.Spectrum(centroided)
  fmt.Fprintf(outputFile, "I\tRTime\t%.5f\n", scan.Time)
  /* Currently not accessible from the Scan object
  fmt.Fprintf(outputFile, "I\tBPI\t%.5f\n", scan.Time) // Base peak intensity
  fmt.Fprintf(outputFile, "I\tBPM\t%.5f\n", scan.Time) // Base peak mass
  fmt.Fprintf(outputFile, "I\tTIC\t%.5f\n", scan.Time) // Total ion current
  */
  for _, peak := range spectrum {
    fmt.Fprintf(outputFile, "%.5f %.5f\n", peak.Mz, peak.I)
  }
}
```