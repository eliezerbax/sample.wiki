import { Component, OnInit } from '@angular/core'; 
import { ActivatedRoute, Router } from '@angular/router'; 
import { SelosService } from '../selos.service'; 
import { Selo } from '../models/selo'; 
import { FormBuilder, FormGroup } from '@angular/forms';

@Component({ 
  selector: 'app-selo-edicao', 
  templateUrl: './selo-edicao.component.html', 
  styleUrls: ['./selo-edicao.component.scss'] }) 
  export class SeloEdicaoComponent 
  
  implements OnInit {
  selo: Selo = { id: 0, nome: '', pontuacaoInicial: 0, pontuacaoFinal: 0, descricao: '' }; 
  seloForm!: FormGroup;

  constructor(private route: ActivatedRoute, private router: Router, private selosService: SelosService, private formBuilder: FormBuilder) { }

  ngOnInit(): void {
    this.seloForm = this.formBuilder.group({ id: [this.selo.id], nome: [this.selo.nome], ano: [this.selo.pontuacaoInicial], pais: [this.selo.pontuacaoFinal], descricao: [this.selo.descricao] });

    const id = this.route.snapshot.params['id'];

    this.selosService.getSeloById(id).subscribe((selo) => {
      this.selo = selo;
      this.seloForm.patchValue(selo);
    });

  }

  salvarEdicao(): void {
    const updatedSelo = { ...this.selo, ...this.seloForm.value }; this.selosService.updateSelo(updatedSelo).subscribe(() => {
      this.router.navigate(['/lista-selo']);
    });
  }

  voltarParaListagem() { this.router.navigate(['/lista-selo']); }
}