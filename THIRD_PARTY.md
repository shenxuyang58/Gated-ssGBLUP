# Source data and third-party notices

The project uses previously published tree breeding data. These notices identify the sources, the changes made in this study and the terms recorded by the providers. Obtain the original files from their providers. The release contains numeric partition indices and derived summaries. Row positions can be linked to source records by someone who obtains the original data in the documented order. No endorsement by any data provider is implied.

## Sources with attribution requirements

- Steven Yates (2025), [EasyGeSe Data, version 3](https://doi.org/10.5281/zenodo.15348871), Zenodo. Data curators include Carles Quesada-Traver and Daniel Ariza-Suarez. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) as recorded in the [dataset metadata](https://api.datacite.org/dois/10.5281/zenodo.15348871). We selected the loblolly pine panel, matched records across sources, extracted the applicable repeated random splits and expressed membership as zero-based row positions. We constructed additional family splits, training masks and evaluation summaries. The primary pine responses come from the separate File S4 source below.
- Fikret Isik, Mohammad Nasir Shalizi and Trevor D. Walker (2026), [Genomic selection validated across two generations of loblolly pine breeding, version 1](https://doi.org/10.6084/m9.figshare.31126867.v1), Figshare. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) as recorded in the [dataset metadata](https://api.datacite.org/dois/10.6084/m9.figshare.31126867.v1). We selected eligible parents and offspring, indexed their training and evaluation sets, grouped family records for internal validation and summarized the resulting performance by training population, trait and trial.

Retain the relevant credits, links, notices and indications of changes when redistributing material covered by these licenses. Their terms continue to apply to the relevant upstream material.

## Dryad deposits

The following data records list [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Please cite the data creators. We aligned genotype, pedigree and phenotype records and generated trait-specific eligibility sets, partitions and summary results. The paragraph for each source identifies the grouping rule.

- Jean Beaulieu, Trevor Doerksen, Sébastien Clément, John MacKay and Jean Bousquet (2014), [white spruce](https://doi.org/10.5061/dryad.6rd6f), [metadata](https://api.datacite.org/dois/10.5061/dryad.6rd6f). We grouped open-pollinated progeny by maternal family.
- Esteban J. Jurcic, Joaquín Dutour, Pamela V. Villalba, Carmelo Centurión, Rodolfo J. C. Cantet, Sebastián Munilla and Eduardo P. Cappa (2025), [Eucalyptus grandis](https://doi.org/10.5061/dryad.pzgmsbczh), [metadata](https://api.datacite.org/dois/10.5061/dryad.pzgmsbczh). We used connected pedigree groups and reported site-adjusted scores alongside total prediction results.
- Zhi-Qiang Chen, John Baison, Jin Pan, Johan Westin, Maria Rosario Garcia Gil and Harry X. Wu (2019), [Norway spruce](https://doi.org/10.5061/dryad.pk0p2nghn), [metadata](https://api.datacite.org/dois/10.5061/dryad.pk0p2nghn). We grouped full siblings, retained the supplied genotype imputation and differentiated measured traits from a derived trait.

## Other inputs and dependencies

- M. F. R. Resende Jr. and coauthors (2012), [Accuracy of genomic selection methods in a standard data set of loblolly pine](https://doi.org/10.1534/genetics.111.137026), *Genetics* 190, 1503–1510. We used File S4 for deregressed targets and compared File S3 in sensitivity analyses. The [article record](https://pmc.ncbi.nlm.nih.gov/articles/PMC3316659/) credits the Genetics Society of America, copyright 2012. The original workbooks and individual tree responses are excluded. Retrieve them from the provider and check its terms before redistribution.
- [ASRgenomics](https://cran.r-project.org/web/packages/ASRgenomics/index.html), [package license file](https://cran.r-project.org/web/packages/ASRgenomics/LICENSE), copyright 2022 VSN International. CRAN lists the package under MIT with a license file. The [ped.pine documentation](https://search.r-project.org/CRAN/refmans/ASRgenomics/html/ped.pine.html) credits the Resende et al. supplementary material. We used the pedigree to derive relationship and family structures. The release excludes the R package, its source and the pedigree object.
- The requirements files list separately installed software. Each dependency retains its own terms. Consult the corresponding project for its license and attribution instructions.

The authors reserve their existing rights in their original contributions. This notice grants no additional license and does not limit rights already available under applicable upstream terms or law.
