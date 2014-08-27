Here you can find functions that work on a spectrum.


**maxPeak** returns the maximally intense peak within the supplied spectrum

	func maxPeak(spectrum ms.Spectrum) (maxIn ms.Peak) {
		for _, peak := range spectrum {
			if peak.I >= maxIn.I {
				maxIn = peak
			}
		}
		return
	}


**mzFilter** outputs the peaks around the supplied mz, with a tolerance in parts per million

	func mzFilter(spectrum ms.Spectrum, mz float64, tol float64) ms.Spectrum {
		return mzIntervalFilter(spectrum, mz-10e-6*tol*mz, mz+10e-6*tol*mz)
	}

**mzIntervalFilter** filters the spectrum for mz's within the interval [min,max), including minMz and excluding maxMZ. A spectrum is sorted by m/z so we can do binary search for two endpoint peaks and get the peaks between them. This gets us O(lg(N)) performance, instead of going over every peak in the spectrum which is O(N).

	func mzIntervalFilter(spectrum ms.Spectrum, minMz float64, maxMz float64) ms.Spectrum {
		lowi := sort.Search(len(spectrum), func(i int) bool { return spectrum[i].Mz >= minMz })
		highi := sort.Search(len(spectrum)-lowi, func(i int) bool { return spectrum[i+lowi].Mz >= maxMz })

		return spectrum[lowi : highi+lowi]
	}
