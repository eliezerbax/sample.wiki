import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

import { SeloFormComponent } from './selo-form/selo-form.component';
import { SelosListaComponent } from './selos-lista/selos-lista.component';
import { SeloEdicaoComponent } from './selo-edicao/selo-edicao.component';

const routes: Routes = [
  { path: '', component: SelosListaComponent },
  { path: 'novo-selo', component: SeloFormComponent },
  { path: 'editar-selo/:id', component: SeloEdicaoComponent },
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
