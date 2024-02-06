import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { ReactiveFormsModule } from '@angular/forms';
import { AppComponent } from './app.component';
import { SeloFormComponent } from './selo-form/selo-form.component';
import { AppRoutingModule } from './app-routing.module';
import { SelosListaComponent } from './selos-lista/selos-lista.component';
import { HttpClientModule } from '@angular/common/http';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatTableModule } from '@angular/material/table';
import { MatIconModule } from '@angular/material/icon'; 
import { MatInputModule } from '@angular/material/input';
import { MAT_DIALOG_DATA, MatDialogModule, MatDialogRef } from '@angular/material/dialog';
import { ConfirmarExclusaoDialog } from './shared/confirmar-exclusao-dialog';
import { SeloEdicaoComponent } from './selo-edicao/selo-edicao.component';

@NgModule({
  declarations: [
    AppComponent,
    SeloFormComponent,
    SelosListaComponent,
    ConfirmarExclusaoDialog,
    SeloEdicaoComponent  
  ],
  imports: [
    BrowserModule,
    ReactiveFormsModule,
    AppRoutingModule,
    HttpClientModule,
    MatGridListModule, 
    MatTableModule,
    MatIconModule,
    MatInputModule,
    MatDialogModule
  ],
  providers: [
    { provide: MAT_DIALOG_DATA, useValue: {} },
    { provide: MatDialogRef, useValue: {} },
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
``