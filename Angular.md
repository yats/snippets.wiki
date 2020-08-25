# Introduction 

# NgModel 

l'attribut ngModel utilisé à l'intérieur des balises des formulaires (input, select...) permet de lier un objet avec le formulaire. 
Angular créé une instance 'FormControl' et la lie le model (objet) avec le formulaire. 

Le 'FormControl' suit le comportement du formulaire et intercepte tout changement de ce dernier. 

ngModel peut être mapper dans un seul sens [] ou avec un double binding (banana binding) [()]


```
                <div class="form-group">
                  <label for="champTicketDelay" class="custom-input-label">Délai Ticket</label>
                  <input *ngIf="ticketCreationService.newTicketBean.ticketCategory;else notEmptyDelaiTicket"
                    id="champTicketDelay" class="form-control form-control-sm text-center"
                    [(ngModel)]="ticketCreationService.newTicketBean.ticketCategory.processingTime" disabled />
                  <ng-template #notEmptyDelaiTicket>
                    <input id="champTicketDelay" class="form-control form-control-sm" disabled />
                  </ng-template>
                </div>
              </div>
```
* ngModel est surtout utilisé pour faire le doubleDataBinding (Dans un seul sens, le binding normal [] suffit
* Ne pas oublier de rajouter FormsModule

## Liens utiles 
[Documentation officielle](https://angular.io/api/forms/NgModel#description)   
[NgModel et Select](https://www.angularjswiki.com/angular/how-to-bind-a-select-element-to-object-in-angular/)

## NgModel & select

Pour lier l'élément selectionné dans une liste avec un objet il faut utiliser [ngValue]
Exemple : 

```
<select class="form-control form-control-sm" id="champSAP" (click)="_sapOnclick()"
                      (change)="_sapOnChange($event)" [(ngModel)]="carteMappingBean">
                      <option value="SAP_EMPTY"></option>
                      <option *ngFor="let carte of ticketService.listCarteMapping" [ngValue]="carte">
                        {{carte.carteDesc}}</option>
</select>
```

Dans l'exemple ci-dessous, l'objet carteMappingBean est alimenté avec la valeur de l'itération carte à chaque fois qu'elle a changée, car c'est la valeur qui a été renseignée dans la balise [ngValue]