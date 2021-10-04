### To calculate Q2, W, xB and -t
```
    auto vqq = beam - ele
    double Q2 = -vqq.M2()
    double W = (beam+targ-ele).M()
    double xB = Q2/(W*W - Mpro*Mpro + Q2);
    double mt = -(pro-targ).M2()
```
### To calculate Trento phi
* using proton
```
    auto lnorm = vqq.Vect().Cross(beam.Vect());
    auto hnorm = pro.Vect().Cross(vqq.Vect());
    double phistar = lnorm.Dot(pro.Vect()) > 0 ? 360 - lnorm.Angle(hnorm)*TMath::RadToDeg() : lnorm.Angle(hnorm)*TMath::RadToDeg();
```
* using meson
```
    auto lnorm = vqq.Vect().Cross(beam.Vect());
    auto hnorm = vqq.Vect().Cross(gg.Vect());
    double phistar = lnorm.Dot(pro.Vect()) > 0 ? 360 - lnorm.Angle(hnorm)*TMath::RadToDeg() : lnorm.Angle(hnorm)*TMath::RadToDeg();
```