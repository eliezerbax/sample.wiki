import { Component, OnInit } from '@angular/core';
import { SelosService } from '../selos.service'; 
import { Selo } from '../models/selo';
import { MatTableDataSource } from '@angular/material/table';
import { Router } from '@angular/router'; 
import { MatDialog } from '@angular/material/dialog';
import { ConfirmarExclusaoDialog } from '../shared/confirmar-exclusao-dialog';

@Component({
  selector: 'app-selos-lista',
  templateUrl: './selos-lista.component.html',
  styleUrls: ['./selos-lista.component.scss']
})
export class SelosListaComponent implements OnInit {
  selos: MatTableDataSource<Selo> = new MatTableDataSource<Selo>([]); 
  displayedColumns: string[] = ['nome', 'ano', 'pais', 'descricao', 'acoes'];
  mostrarFormulario = false;

  constructor(private selosService: SelosService, 
              private router: Router,
              private dialog: MatDialog) { }

  ngOnInit(): void {
    this.selosService.getSelos().subscribe((selos) => {
      this.selos = new MatTableDataSource<Selo>(selos);
    });
  }

  toggleFormulario(): void {
    this.router.navigate(['novo-selo/']); 
  }

  editarSelo(seloId: number) {
    this.router.navigate([`editar-selo/${seloId}`]);
  }
  
  excluirSelo(selo: Selo) {
    this.selosService.deleteSelo(selo.id).subscribe(() => {            
      this.selos.data = this.selos.data.filter(item => item.id !== selo.id);
    });
  }

  confirmarExclusao(selo: Selo): void {
    const dialogRef = this.dialog.open(ConfirmarExclusaoDialog, {
      data: { nome: selo.nome }, 
    });
  
    dialogRef.afterClosed().subscribe((result) => {
      if (result) {        
        this.excluirSelo(selo);
      }
    });
  }
}
